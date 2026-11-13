# syntax=docker/dockerfile:1
# ============================================================
# Stage 1: Lambda Web Adapter バイナリを取得
# ============================================================
FROM public.ecr.aws/awsguru/aws-lambda-adapter:0.8.4 AS lambda-adapter

# ============================================================
# Stage 2: TypeScript ビルド
# ============================================================
# Node.js は 24 系を採用する。
# ・node:20 は 2026-04 にサポート終了（EOL）となり、以降セキュリティ修正が提供されない
# ・マイナー以下は固定しない（node:24-alpine は 24.x の最新を取得）ことで、
#   セキュリティ修正を含む更新を自動的に取り込む
FROM node:24-alpine AS builder
WORKDIR /build

# 依存関係のインストール（キャッシュ最適化）
COPY app/package*.json ./
# ビルドには devDependencies（typescript / @types/node）が必要なので全依存を導入し、
# 本番イメージへ渡す直前に devDependencies を削除する（後段の npm prune）。
RUN npm ci

COPY app/tsconfig.json ./
COPY app/src ./src
RUN npx tsc --project tsconfig.json

# 実行イメージに devDependencies を持ち込まない（不要パッケージの混入＝攻撃面の増加を防ぐ）
RUN npm prune --omit=dev

# ============================================================
# Stage 3: 実行イメージ
# ============================================================
# 実行側も 24 系の最新を使用（マイナー固定なし）
FROM node:24-alpine AS runner
WORKDIR /app

# Lambda Web Adapter を Extension として配置
COPY --from=lambda-adapter /lambda-adapter /opt/extensions/lambda-adapter

# ビルド済みアプリをコピー
COPY --from=builder /build/dist ./dist
COPY --from=builder /build/node_modules ./node_modules

# ヤマトマスタファイルをイメージに焼き付け
COPY YTCMST ./YTCMST

# Lambda Web Adapter の設定
ENV PORT=8080
ENV AWS_LWA_READINESS_CHECK_PATH=/health
ENV AWS_LWA_READINESS_CHECK_PROTOCOL=http

# サーバ起動コマンド
CMD ["node", "dist/index.js"]
