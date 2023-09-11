## 사용자 상태 관리 관련 hook

[참고 문서](https://wonsss.github.io/library/react-query/#useauth%EC%97%90%EC%84%9C-query-cache-%EA%B0%92-%EC%84%A4%EC%A0%95)

### useAuth

- 반환값: `return { signIn, signUp, signOut };`
- signIn, signUp, signOut 함수를 통해 로그인, 로그아웃, 회원가입을 담당
```
// 예시
const { signIn, signUp, signOut } = useAuth();

signIn({ email, password });

signUp({ email, fullName, password });

signOut();

```

### useUser

- 반환값: `return { user, updateUser, clearUser };`
- 회원가입, 로그인, 로그아웃 등 사용자 상태에 변경이 생길 시 로컬 스토리지와 리액트 쿼리의 사용자 데이터 변경을 담당
- **user**
  - user의 정보와 토큰 값이 담겨있는 리액트 쿼리 값
    - user.user: user 정보(fullName, email, 사용자 id 등)
    - user.token: 사용자 JWT token
- updateUser: signIn, signUp 호출 시 사용자 정보 업데이트
- clearUser: signOut 호출 시 사용자 정보 삭제