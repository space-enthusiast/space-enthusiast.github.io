---
title: "모든 작업 자동화 하기"
description: "VPS와 핸드폰(adb, Tailscale)으로 컴퓨터 작업과 핸드폰 작업을 전부 자동화하는 환경 정리"
date: 2026-11-29
tags: ["automation", "adb", "tailscale", "claude-code"]
categories: ["automation"]
---

우리가 온라인으로 하는 작업은 크게 두 가지로 나눌 수 있다.

1. **컴퓨터로 하는 작업**
2. **핸드폰으로 하는 작업**

이 블로그에서는 내가 이 두 가지 작업을 전부 어떻게 자동화하는지 적어보려고 한다.

# 구조

![전체 구조](/assets/automate-everything/overview.png)

![연결 순서](/assets/automate-everything/connect.png)

# 셋팅하면서 만난 한계점

## 1. VPS와 Oracle Linux와 headless Chrome을 이용한 문제점

처음에는 **Oracle Cloud의 Oracle Linux에서 headless Chrome**으로 시도했다. 그런데 얼마 안 가서 벽에 부딪혔다. 페이지는 열리는데 **컴포넌트가 제대로 렌더링되지 않아서** 누르거나 입력해야 할 게 안 보이거나 동작하지 않았다.

찾아보니 headless에서 흔한 문제라고 한다.

결국 OS를 **Ubuntu로 바꾸고 데스크톱 환경을 올려서**, 화면이 있는 일반 Chrome을 띄워 쓰고 있다. 사람이 쓰는 브라우저 환경을 최대한 그대로 따라한 셈이다.

## 2. VPS outbound IP가 클라우드 IP

이렇게 셋팅해서 쓰다 보니 또 문제가 나왔다. VPS에서 나가는 IP가 **클라우드(데이터센터) IP**라서 몇몇 서비스가 아예 막혔다.

그래서 **핸드폰을 Tailscale exit node로** 만들어서 우회했다. VPS의 트래픽이 폰을 거쳐서 나가니까, 서비스 입장에서는 평범한 폰 회선에서 온 요청으로 보인다.

![exit node 우회](/assets/automate-everything/exit-node.png)

추가로 핸드폰 데이터는 **IPv6를 쓰고 IP가 고정이 아니다.** 의도한 건 아니지만, IP를 옮겨 다니기에 꽤 괜찮은 선택지이기도 하다.

## 3. secret이 Claude 서버를 거친다

자동화를 하다 보면 결국 로그인이 나온다. 그런데 비밀번호나 인증번호를 chat에 치면 **secret이 Claude 서버를 거쳐서** VPS로 간다. 이게 별로였다.

그래서 **secret 입력 스킬**을 만들었다. VPS가 tailnet 안에서만 열리는 입력 폼을 띄우고, 나는 폰에서 그 폼에 secret을 입력한다. 이 폼은 **Claude가 서비스에 맞춰 만든다.** 서비스마다 필요한 값이 다르니까(아이디와 비밀번호, 인증번호, PIN 등) 로그인하려는 서비스에 필요한 칸만 넣는다. VPS는 받은 값을 로그인 창에 바로 타이핑하고, Claude 세션에는 "제출됨"이라는 사실만 돌아간다. secret은 Tailscale로 연결된 구간으로만 지나간다.

![secret 입력](/assets/automate-everything/secret.png)

# 장점과 단점

## 장점

- **24시간 돈다.** 내가 자는 동안에도 VPS와 폰에서 작업이 이어진다.
- **핸드폰과 컴퓨터로 접속할 수 있는 모든 서비스를 다룰 수 있다.** 호텔 예약, 자동화, 블로깅, 결제 등 모든 것이 가능하다.

## 단점

VPS, 폰, Tailscale 중 한 곳만 뚫려도 전부 뚫리고, adb 권한이 사실상 폰 전체라 너무 넓으며, 자동화 대상이면서 exit node인 폰 하나에 역할이 몰려 있다.

# 후기

지금은 내가 원하는 거의 모든 것을 자동화할 수 있다. 많은 AI 비서 플랫폼들이 만들고 싶어 하는 것도 이와 비슷한 모습이라고 생각한다.

이 구조가 보안이나 권한 면에서 훌륭한 해결 방법이라고 생각하지는 않는다. 그래도 나에게 필요한 거의 모든 유즈케이스를 해결해 준다.

앞으로는 보안적으로 조금 더 안전하게 만들 방법을 연구해 볼 예정이다.
