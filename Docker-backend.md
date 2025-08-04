```
FROM node:16-bullseye-slim as runtime-stage

WORKDIR /usr/src/app

RUN mkdir -p /home/work/unison

COPY ./backend/ ./backend/

RUN apt-get update 
RUN apt-get install -y build-essential openssl vim 

# Python環境に必要なライブラリインストール
RUN apt-get update && apt-get install -y --no-install-recommends wget build-essential libreadline-dev \ 
libncursesw5-dev libssl-dev libsqlite3-dev libgdbm-dev libbz2-dev liblzma-dev zlib1g-dev uuid-dev libffi-dev libdb-dev

# 公式サイトからバージョン指定してPythonインストール
RUN wget --no-check-certificate https://www.python.org/ftp/python/3.11.6/Python-3.11.6.tgz \
&& tar -xf Python-3.11.6.tgz \
&& cd Python-3.11.6 \
&& ./configure --enable-optimizations\
&& make \
&& make install

RUN pip3 install numpy
RUN pip3 install scipy

WORKDIR /usr/src/app/backend

RUN npm ci && \
  npm cache clean --force --loglevel=error

RUN npm run build

CMD [ "node", "dist/index.js" ]
```