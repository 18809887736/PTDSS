# syntax=docker/dockerfile:1
# PTDSS 前端（Vue 3）多阶段构建：node + pnpm 构建 → nginx 提供静态页面并反代后端 API
# 源码通过 compose 的 additional_contexts（名为 src）传入，宿主机无需安装 node / pnpm

ARG NODE_VERSION=22

FROM node:${NODE_VERSION}-alpine AS build
# vben 的 prepare 脚本会调用 git / lefthook；CI=true 时跳过 git 钩子安装
ENV CI=true
ARG PNPM_VERSION=11.16.0
ARG NPM_REGISTRY=https://registry.npmmirror.com
ARG APK_MIRROR=mirrors.aliyun.com
# 构建容器不走宿主机代理，Alpine 官方源（node 镜像中为 cdn.alpinelinux.org）在国内直连很慢，统一改写为镜像源
RUN sed -i -E "s#^https?://[^/]+(/alpine)?/#https://${APK_MIRROR}/alpine/#" /etc/apk/repositories \
 && apk add --no-cache git \
 && npm config set registry "$NPM_REGISTRY" \
 && npm install -g "pnpm@${PNPM_VERSION}" \
 && pnpm config set registry "$NPM_REGISTRY"
WORKDIR /app
COPY --from=src . .
# 去掉宿主机（frontend-dev 生成）的 node_modules，保证镜像内依赖干净
RUN find . -name node_modules -type d -prune -exec rm -rf {} +
RUN --mount=type=cache,id=ptdss-pnpm-store,target=/pnpm/store \
    if [ -f pnpm-lock.yaml ]; then \
      pnpm install --frozen-lockfile --store-dir /pnpm/store; \
    else \
      pnpm install --store-dir /pnpm/store; \
    fi
ARG BUILD_CMD="pnpm build"
RUN sh -c "$BUILD_CMD"
ARG DIST_DIR=dist
RUN test -f "$DIST_DIR/index.html" || { echo "未找到 $DIST_DIR/index.html，请检查 FRONTEND_DIST_DIR"; exit 1; } \
 && mv "$DIST_DIR" /out

FROM nginx:stable-alpine
# 模板中的 ${API_PREFIX}、${BACKEND_UPSTREAM} 由 nginx 镜像启动时用环境变量替换
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /out /usr/share/nginx/html
