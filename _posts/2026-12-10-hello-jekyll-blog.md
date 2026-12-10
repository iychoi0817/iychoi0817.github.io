---
layout: post
title: Jekyll로 GitHub 블로그 시작하기
date: 2026-12-10 15:00 +0900
tags: [jekyll, github-pages, blog]
toc: true
---
GitHub Pages와 Jekyll로 블로그를 만들었다. 첫 글은 블로그를 세팅하면서 만난 문제와 해결 과정을 기록해 둔다.
{: .message }

## 환경

- macOS (Apple Silicon)
- Homebrew로 설치한 Ruby 4.0
- Jekyll 4.4.1
- 테마: [Not Pure Poole](https://github.com/vszhub/not-pure-poole)

## 1. Jekyll 설치

```bash
gem install jekyll bundler
```

설치는 됐는데 `jekyll` 명령을 실행하면 이런 에러가 났다.

```
zsh: command not found: jekyll
```

Homebrew Ruby로 설치한 gem의 실행 파일은 `/opt/homebrew/lib/ruby/gems/4.0.0/bin`에 들어가는데, 이 경로가 `PATH`에 없어서 생긴 문제였다. `~/.zshrc`에 경로를 추가해서 해결했다.

```bash
echo 'export PATH="/opt/homebrew/lib/ruby/gems/4.0.0/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

## 2. 비어 있지 않은 폴더에 사이트 만들기

저장소 폴더에 이미 `README.md`가 있어서 `jekyll new ./`가 거부됐다. `--force`를 붙이면 Jekyll 파일만 추가로 만들어 준다(`.git`은 그대로 남는다).

```bash
jekyll new ./ --force
```

## 3. `bigdecimal` 로드 에러

`bundle exec jekyll serve`를 실행하자 이번엔 이런 에러가 났다.

```
cannot load such file -- bigdecimal (LoadError)
```

Ruby 3.4부터 `bigdecimal`이 기본 gem에서 빠졌는데, Jekyll이 쓰는 Liquid가 아직 이 gem을 불러오기 때문이다. `Gemfile`에 직접 추가하면 된다. 로컬 서버(`jekyll serve`)에 필요한 `webrick`도 같은 이유로 함께 넣었다.

```ruby
gem "bigdecimal"
gem "webrick"
```

## 4. 테마 적용

테마 파일을 저장소에 그대로 복사해서 적용했다. 그런데 테마가 2020년에 만들어진 것이라 몇 가지 손볼 곳이 있었다.

- `Gemfile.lock`이 bundler 2.1.4에 고정돼 있어서 Ruby 4.0에서 실행이 안 됐다 → 삭제 후 `bundle install`로 새로 생성
- `not-pure-poole.gemspec`이 Jekyll을 `~> 3.9`로 묶어 둠 → `">= 3.9", "< 5.0"`으로 완화
- `jekyll new`가 만든 `index.markdown`, `about.markdown`이 테마의 `index.html`, `about.md`와 주소가 겹침 → 삭제
- `_config.yml`, `_data/social.yml`에 남아 있던 테마 제작자 정보를 내 정보로 교체

## 5. 배포

`main` 브랜치에 푸시하면 GitHub Pages가 알아서 빌드하고 배포해 준다. 참고로 GitHub Pages는 저장소의 `Gemfile`을 쓰지 않고 자체 Jekyll 환경으로 빌드하기 때문에, 로컬과 버전이 조금 다를 수 있다.

로컬에서 미리 보려면:

```bash
bundle exec jekyll serve
```

브라우저에서 <http://localhost:4000>을 열면 된다.

## 마무리

설치보다 버전 호환 문제를 맞추는 데 시간이 더 걸렸다. 앞으로 이 블로그에 공부한 내용을 꾸준히 정리해 볼 생각이다.
