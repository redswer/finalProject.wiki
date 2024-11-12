
# ✔️ 로그인
 - 로그인 시 Axios를 사용하여 비동기 방식으로 DB에 저장된 ID / PW 를 불러와 입력된 값과 비교하여 로그인
 - 아이디 및 비밀번호 입력 시 유효성 검사 실시 후 통과하지 못하면 알림 표시, 통과하면 로그인 버튼 활성화
 - 아이디 저장 체크박스 선택 후 로그인 후 다음 로그인 시 아이디가 저장되어 있는 상태 유지
 - 로그인 성공 시 session 생성 후 메인 페이지로 이동

 💻 code
<details>
<summary>Login.JSX (script)</summary>
`

    // ** 아이디 저장
    const [rememberID, setRememberID] = useState(false);

    useEffect(() => {
        const saveID = localStorage.getItem('saveID');
        if (saveID != null && saveID != '') {
            setId(saveID);
            setRememberID(true);
        }
    }, []);
    // ==============================================

    // ** 유효성 검사
    const [id, setId] = useState('');
    const [password, setPassword] = useState('');

    const [loginError, setLoginError] = useState('');

    const specialCharacterRegex = /[!@#$%^&*(),.?":{}|<>]/;
    const languageRegex = /[ㄱ-ㅎ가-힣]/;

    const validateLogin = () => {
        if (id === '') {
            setLoginError('아이디를 입력하세요');
        } else if (password === '') {
            setLoginError('패스워드를 입력하세요');

            // 비밀번호 표시 체크박스를 체크했을 때  (input 의 type 이 text로 변경되었을 때)
        } else if (languageRegex.test(password)) {
            setLoginError('비밀번호에는 한글이 포함될 수 없습니다.');
        } else {
            setLoginError('');
        }
    }

    // ========================================================
    // ** 비밀번호 표시

    const [showPassword, setShowPassword] = useState(false);

    // =========================================================
    // ** 로그인 버튼 활성화
    const [button, setButton] = useState(true);

    function changeButton() {
        id.includes('@') && specialCharacterRegex.test(password) &&
            password.length >= 7 && password.length <= 15 ? setButton(false) : setButton(true);
    }

    // ==========================================================
    // ** 엔터 키 누름
    const handleEnterKey = (e) => {
        if (e.key === 'Enter') {
            if (e.target.id === 'id') {
                document.getElementById('password').focus();
            } else if (e.target.id === 'password') {
                logInButton();
            }
        }
    }

    // ===========================================================
    // ** 로그인 데이터 전송
    const logInButton = () => {
        if (rememberID) {
            localStorage.setItem('saveID', id);
        } else {
            localStorage.removeItem('saveID');
        }

        axios({
            url: "/user/login",
            method: 'post',
            headers: { 'Content-Type': 'application/json' },
            data: {
                id: id,
                password: password
            }
        }).then((res) => {
            sessionStorage.setItem('user', JSON.stringify(res.data));
            sessionStorage.setItem('loginID', res.data.id);
            sessionStorage.setItem('loginName', res.data.name);

            alert("로그인 완료");
            navigate('/');
        }).catch((error) => {
            if (error.response.status == 401) {
                alert('비밀번호가 일치하지 않습니다.');
            } else {
                alert('없는 아이디입니다.');
            }
            window.location.reload();
        });
    }

`
</details>
<details>
<summary>LoginController.java</summary>
`

	@PostMapping("/login")
	public ResponseEntity<User> login(@RequestBody User request) {
		String id = request.getId();
		String password = request.getPassword();	
		
		User entity = service.selectOne(id);
		
		if (entity != null && passwordEncoder.matches(password, entity.getPassword())) {
			return new ResponseEntity<>(entity, HttpStatus.OK);
		} else if (entity == null) {
			return new ResponseEntity<>(HttpStatus.BAD_GATEWAY);
		} else {
			return new ResponseEntity<>(HttpStatus.UNAUTHORIZED);
		}
	}

`
</details>

# ✔️ 아이디 찾기

 💻 code
<details>
<summary>Login.JSX (script)</summary>
</details>

# ✔️ 비밀번호 찾기
 💻 code
<details>
<summary>Login.JSX (script)</summary>
</details>