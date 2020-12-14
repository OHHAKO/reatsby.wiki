[NextJS](nextjs)는 세 가지 랜더링 방식을 지원합니다:

- 빌드타임에 미리 HTML을 생성 (static generation)
- 런타임에 서버 측에서 HTML을 생성 (server-side rendering)
- 런타임에 브라우저 측에서 HTML을 생성 (client-side rendering)

세 가지 랜더링 방식이 어떻게 다른지, `getStaticProps()`와 `getServerSideProps()`가 각각 언제 호출되는지, 세 가지 렌더링 방식이 모두 필요한 이유가 무엇인지 등을 정리했습니다.

## 빌드타임

데이터를 아예 사용하지 않는 페이지나 동적인 데이터를 필요로 하지 않는 페이지는 빌드타임에 HTML을 미리 생성해둡니다.

```mermaid
sequenceDiagram
  Developer->>+Server: 서버 시작
  Server->>Server: getStaticProps()를 호출하여 HTML을 미리 생성
  Server-->>-Developer: (서버 시작됨)
```



## 정적 HTML 요청

브라우저가 정적 HTML을 요청하면 서버에서는 아무런 추가적인 작업도 하지 않고 빌드타임에 만들어둔 HTML을 전송하기만 하면 됩니다. 따라서 응답 속도도 빠르고 서버 부하도 적습니다.

```mermaid
sequenceDiagram
  Browser->>+Server: 페이지 요청
  Server-->>-Browser: (미리 생성해둔 HTML)
```

## 동적 HTML 첫 요청

브라우저를 열고 사이트에 처음 접속하여 동적 HTML을 요청하는 경우, 서버에서 해당 페이지의 `getServerSideProps()`를 호출하여 데이터를 얻어낸 후, 이 데이터로 HTML을 만들어서 전송합니다. HTML 랜더링을 서버측에서 하기 때문에 SSR(server-side rendering)이라고 부릅니다.

```mermaid
sequenceDiagram
  Browser->>+Server: 페이지 요청
  Server->>Server: getServerSideProps()를 호출하여 데이터 생성
  Server->>Server: 데이터로 HTML을 생성
  Server-->>-Browser: (생성된 HTML)
```

## 동적 HTML 두번째 요청

브라우저에서 사이트 내 링크를 클릭하여 두번째 요청을 보내는 경우에는 HTML을 반복적으로 전송하는 대신 화면 갱신에 필요한 데이터만 전송하여 서버 부하도 줄이고 전송되는 데이터의 양도 줄일 수 있습니다. 결과적으로 화면 전환 성능이 더 빨라집니다. HTML 랜더링을 브라우저에서 하기 때문에 클라이언트측 랜더링(client-side rendering)이라고 부릅니다.

```mermaid
sequenceDiagram
  Browser->>+Server: 데이터 요청
  Server->>Server: getServerSideProps()를 호출하여 데이터 생성
  Server-->>-Browser: (생성된 JSON)
  Browser->>Browser: 데이터로 HTML을 생성
```

## 세가지 랜더링 방식이 모두 필요한 이유

**정적 HTML**은 가장 빠르지만, 이것만으로는 로그인한 사용자가 누구인지에 따라 서로 다른 내용을 보여주거나 주가 정보 등 계속 변하는 정보를 보여줄 수 없기 때문에 동적인 랜더링 방식이 필요합니다.

2000년대 초반까지는 주로 **서버측 랜더링**만을 사용했습니다. 하지만 이렇게 하면 화면의 내용이 일부만 바뀌는 경우에도 매번 전체 HTML을 다시 만들어서 전송하기 때문에  속도도 느려지고 서버 부하도 커지며 네트워크를 통해 전송되는 데이터의 양도 많아집니다.

2000년대 중반 이후에는 동적으로 데이터를 받아오는 기술(Ajax)이 널리 보급되면서, **클라이언트측 랜더링**만 지원하는 사이트들이 늘어나기 시작했습니다. 클라이언트측 랜더링을 하면 첫 접속 이후 링크를 클릭해서 다른 페이지로 이동할 때 새 화면을 그리기 위해 필요한 데이터만 받아오면 되기 때문에 속도도 빠르고 서버 부하도 줄어들며 네트워크를 통해 전송되는 데이터의 양도 줄어듭니다.

하지만 두 가지 문제가 있습니다.

1. HTML 랜더링이 브라우저에서 이루어지기 때문에 봇을 통해 데이터를 수집하는 검색엔진에서는 사이트의 콘텐츠를 제대로 수집할 수 없게 되어, 검색엔진최적화(SEO; search engine optimization)에 지장이 생깁니다.
2. 첫 방문시에는 절반만 그려진(주로 헤더, 풋터, 사이드바 등 데이터 없이 그릴 수 있는 영역들) HTML이 전송되고, 그 이후에 데이터를 추가로 전송 받아야만 화면을 마저 그릴 수 있게 됩니다. 브라우저와 서버 사이에서 두 번의 통신이 오가기 때문에(2 round-trips), 전체 HTML이 그려지기까지 더 오랜 시간이 걸립니다.

```mermaid
sequenceDiagram
  Browser->>+Server: 페이지 요청
  Server-->>-Browser: 절반만 랜더링된 HTML을 전송
  Browser->>+Server: 데이터 요청
  Server->>Server: getServerSideProps()를 호출하여 데이터 생성
  Server-->>-Browser: (생성된 JSON)
  Browser->>Browser: 데이터를 이용하여 HTML 나머지 부분을 생성
```

2010년대 중반 이후에는 **서버측 랜더링**과 **클라이언트측 랜더링**을 모두 지원하여, 두 방식의 장점만 취하는 기술이 나오기 시작했습니다. **첫 방문인 경우 또는 검색엔진봇이 방문하는 경우**에는 서버측 랜더링을 해서 브라우저와 서버 사이의 통신을 1회로 줄이고 검색엔진최적화도 잘 되도록 합니다. **첫 방문 이후 링크를 클릭하여 이동하는 경우**에는 클라이언트측 랜더링을 사용하여 데이터만 받아와서 화면을 빠르게 갱신합니다.


