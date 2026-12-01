FROM node:22-bookworm AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps

COPY . .
ARG GATSBY_CPU_COUNT=2
RUN GATSBY_CPU_COUNT=${GATSBY_CPU_COUNT} npm run build

FROM nginx:stable-alpine

# Compose supplies this build argument and overrides PORT at runtime.
ARG EDUWRENCH_FRONTEND_PORT=8000
ENV PORT=${EDUWRENCH_FRONTEND_PORT}
ENV NGINX_ENVSUBST_FILTER="^PORT$"

COPY nginx-default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/public/ /usr/share/nginx/html/

EXPOSE ${EDUWRENCH_FRONTEND_PORT}
