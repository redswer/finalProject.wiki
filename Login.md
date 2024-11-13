
# 📌 로그인
 - 로그인 시 Axios를 사용하여 비동기 방식으로 DB에 저장된 ID / PW 를 불러와 입력된 값과 비교하여 로그인
 - 아이디 및 비밀번호 입력 시 유효성 검사 실시 후 통과하지 못하면 알림 표시, 통과하면 로그인 버튼 활성화
 - 아이디 저장 체크박스 선택 후 로그인 후 다음 로그인 시 아이디가 저장되어 있는 상태 유지
 - 로그인 성공 시 session 생성 후 메인 페이지로 이동

### 💻 code
<details>
<summary>Login.JSX (script)</summary>

```javascript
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

```

</details>
<details>
<summary>LoginController.java (login)</summary>

```java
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
```

</details>

### 📷 Views
<details>
<summary>로그인 페이지 (기본)</summary>

![로그인 이미지](https://github.com/redswer/finalProject/blob/main/views/user/Login.png)

</details>

</details>

<details>
<summary>로그인 페이지 (유효성 검사)</summary>

![로그인 이미지](https://github.com/redswer/finalProject/blob/main/views/user/Login_vaild_check.png)

</details>

<details>
<summary>로그인 페이지 (로그인 버튼 활성화)</summary>

![로그인 이미지](https://github.com/redswer/finalProject/blob/main/views/user/Login_valid_check_complete.png)

</details>

---------


# 📌 회원정보 찾기
 - 아이디 찾기, 비밀번호 찾기를 각각 컴포넌트로 구분하여 탭 선택 방식으로 구현

### 💻 code
<details>
<summary>FindUserInfo.JSX (script)</summary>

```javascript
import { Link } from "react-router-dom";
import FindId from "./FindId";
import FindPassword from "./FindPassword";
import './FindUserInfo.css';
import { useState } from "react";
import { TbAlertSquare } from "react-icons/tb";

function FindUserInfo() {
    const [selectedTab, setSelectedTab] = useState("findId");

    const findId = () => {
        setSelectedTab("findId");
    }

    const findPassword = () => {
        setSelectedTab("findPassword");
    }

    return (
        <div className="FindUserInfo d-flex">
            <div className="findUserInfo_logo_container d-flex">
                <Link to={'/'} className="findUserInfo_Link">
                    <img src="img/fox_logo.png" alt="findUserInfo_logo" className="find_userInfo_logo" />
                </Link>
                <span><h1>회원정보 조회</h1></span>
            </div>
            <div className="findUserInfo_sub_text d-flex"><TbAlertSquare className="findUserInfo_sub_text_icon" />정보를 정확하게 입력해주세요.</div>
            <div className="findUserInfo_select_container">
                <ul className="findUserInfo_select d-flex">
                    <li
                        className={`findUserInfo_select_id ${selectedTab === "findId" ? "selected" : ""
                            }`}
                        onClick={findId}
                    >
                        아이디 찾기
                    </li>
                    <li
                        className={`findUserInfo_select_password ${selectedTab === "findPassword" ? "selected" : ""
                            }`}
                        onClick={findPassword}
                    >
                        비밀번호 찾기
                    </li>
                </ul>
            </div>
            <div id="findInfo_container">
                {selectedTab === "findId" ? <FindId /> : <FindPassword />}
            </div>
        </div>
    );
}
export default FindUserInfo;
```

</details>

## ✔️ 아이디 찾기
 - 이름, 생년월일, 전화번호가 일치하면 DB 에서 아이디를 반환
 - 입력 창에서 focus 이동하면 유효성 검사 실시
 - 유효성 검사 통과하면 찾기 버튼 활성화

 💻 code
<details>
<summary>FindId.JSX (script)</summary>

```javascript
    const navigate = useNavigate();


    const [name, setName] = useState('');
    const [birthday, setBirthday] = useState('');
    const [phone_number, setPhone_number] = useState('');

    const [nameError, setNameError] = useState('');
    const [birthdayError, setBirthdayError] = useState('');
    const [phone_numberError, setPhone_numberError] = useState('');

    const nameRegex = /^[가-힣a-zA-Z]*$/;
    const birthdayRegex = /^\d{8}$/;
    const phone_numberRegex = /^010\d{7,8}$/;

    const validateName = () => {
        if (name.length < 2 || !nameRegex.test(name)) {
            setNameError("유효한 이름이 아닙니다.");
        } else {
            setNameError('');
        }
    }

    const currentDate = new Date();
    const inputDate = new Date(
        parseInt(birthday.substring(0, 4)),
        parseInt(birthday.substring(4, 6)) - 1, // 월은 0부터 시작하므로 -1
        parseInt(birthday.substring(6, 8))
    );
    const validateBirthday = () => {
        if (!birthdayRegex.test(birthday) || (inputDate > currentDate)) {
            setBirthdayError("올바른 생년월일 형식이 아닙니다.");
        } else {
            setBirthdayError('');
        }
    }

    const validatePhone_number = () => {
        if (!phone_numberRegex.test(phone_number)) {
            setPhone_numberError("010으로 시작하는 숫자만 입력해주세요.");
        }
    }

    // ================================
    // ** 버튼 활성화
    const [findIdButton, setFindIdButton] = useState(true);

    function changeButton() {
        name.length >= 2 && nameRegex.test(name) && birthdayRegex.test(birthday) &&
            phone_numberRegex.test(phone_number) && inputDate < currentDate
            ? setFindIdButton(false) : setFindIdButton(true);
    }

    // ==================================
    // ** 취소 버튼 클릭 시 로그인 페이지로

    function pageToLogin() {
        navigate('/LogIn');
    }

    // ==================================
    // ** 데이터 전송
    const findIdSubmit = () => {
        axios({
            url: "/user/findId",
            method: 'post',
            headers: { 'Content-Type': 'application/json' },
            data: {
                name: name,
                birthday: birthday,
                phone_number: phone_number
            }
        }).then((res) => {
            alert(name + "님의 아이디는 " + res.data + "입니다.");
            navigate('/LogIn');
        }).catch((err) => {
            alert(err.response.data);
            window.location.reload();
        });
    }

    // =================================
    // ** 엔터 키 설정
    const handleEnterKey = (e) => {
        if (e.key === 'Enter') {
            e.preventDefault();

            if (e.target.id === 'find_id_name') {
                document.getElementById('find_id_birthday').focus();
            } else if (e.target.id === 'find_id_birthday') {
                document.getElementById('find_id_phone_number').focus();
            } else if (e.target.id === 'find_id_phone_number') {
                findIdSubmit(e);
            }
        }
    }
```

</details>

<details>
<summary>UserController.java (findId)</summary>

```java
	@PostMapping("/findId")
	public ResponseEntity<String> findId(@RequestBody User request) {
		String res = service.findId(request.getName(), request.getBirthday(), request.getPhone_number());
		if (res != null) {
			return new ResponseEntity<> (res, HttpStatus.OK);
		} else {
			return new ResponseEntity<> ("입력하신 정보가 일치하지 않습니다.", HttpStatus.BAD_GATEWAY);
		}
	}
```

</details>

### 📷 Views
<details>
<summary>아이디 찾기 (기본)</summary>

![아이디 찾기](https://github.com/redswer/finalProject/blob/main/views/user/Findid.png)

</details>

</details>

<details>
<summary>아이디 찾기 (유효성 검사)</summary>

![아이디 찾기](https://github.com/redswer/finalProject/blob/main/views/user/Findid_valid_check.png)

</details>

<details>
<summary>아이디 찾기 (확인 버튼 활성화)</summary>

![아이디 찾기](https://github.com/redswer/finalProject/blob/main/views/user/Find_id_vaild_check_complete.png)

</details>

---------

 ## ✔️ 비밀번호 찾기
 - 아이디, 이름, 생년월일, 전화번호가 일치하면 새로운 비밀번호를 메일(아이디) 로 전송
 - 입력 창에서 focus 이동하면 유효성 검사 실시
 - 유효성 검사 통과하면 찾기 버튼 활성화

### 💻 code
<details>
<summary>FindPassword.JSX (script)</summary>

```javascript
    const navigate = useNavigate();

    const [id, setId] = useState('');
    const [name, setName] = useState('');
    const [birthday, setBirthday] = useState('');
    const [phone_number, setPhone_number] = useState('');

    const [idError, setIdError] = useState('');
    const [nameError, setNameError] = useState('');
    const [birthdayError, setBirthdayError] = useState('');
    const [phone_numberError, setPhone_numberError] = useState('');

    const nameRegex = /^[가-힣a-zA-Z]*$/;
    const phone_numberRegex = /^010\d{7,8}$/;
    const birthdayRegex = /^(19|20)\d{2}(0[1-9]|1[0-2])(0[1-9]|[12][0-9]|3[01])$/;
    // => 19나 20으로 시작하는 연도 + 2자리 월(01 ~ 12) + 2자리 일 (01 ~ 31)

    const validateId = () => {
        if (!id.includes('@')) {
            setIdError("유효한 아이디가 아닙니다.");
        } else {
            setIdError('');
        }
    }

    const validateName = () => {
        if (name.length < 2 || !nameRegex.test(name)) {
            setNameError("유효한 이름이 아닙니다.");
        } else {
            setNameError('');
        }
    }

    // ** 생년월일 현재 날짜보다 과거만 가능하도록
    const currentDate = new Date();
    const inputDate = new Date(
        parseInt(birthday.substring(0, 4)),
        parseInt(birthday.substring(4, 6)) - 1, // 월은 0부터 시작하므로 -1
        parseInt(birthday.substring(6, 8))
    );
    const validateBirthday = () => {
        if (!birthdayRegex.test(birthday) || (inputDate > currentDate)) {
            setBirthdayError("올바른 생년월일 형식이 아닙니다.");
        } else {
            setBirthdayError('');
        }
    }

    const validatePhone_number = () => {
        if (!phone_numberRegex.test(phone_number)) {
            setPhone_numberError("010으로 시작하는 숫자만 입력해주세요.");
        } else {
            setPhone_numberError('');
        }
    }

    // ================================
    // ** 버튼 활성화
    const [findPasswordButton, setFindPasswordButton] = useState(true);

    function changeButton() {
        name.length >= 2 && nameRegex.test(name) && birthdayRegex.test(birthday) &&
            phone_numberRegex.test(phone_number) && id.includes('@') &&
            inputDate < currentDate
            ? setFindPasswordButton(false) : setFindPasswordButton(true);
    }

    // ==================================
    // ** 취소 버튼 클릭 시 로그인 페이지로
    function pageToLogin() {
        navigate('/LogIn');
    }

    // ===================================
    // ** 데이터 전송

    const findPassword = () => {
        axios({
            url: "/user/findPassword",
            method: 'post',
            headers: { 'Content-Type': 'application/json' },
            data: {
                id: id,
                name: name,
                birthday: birthday,
                phone_number: phone_number
            }
        }).then((res) => {
            alert(res.data);
            navigate('/LogIn');
        }).catch(() => {
            alert('입력하신 정보가 일치하지 않습니다.');
        });
    }

    // =================================
    // ** 엔터 키 설정
    const handleEnterKey = (e) => {
        if (e.key === 'Enter') {
            e.preventDefault();

            if (e.target.id === 'find_pw_id') {
                document.getElementById('find_pw_name').focus();
            } else if (e.target.id === 'find_pw_name') {
                document.getElementById('find_pw_birthday').focus();
            } else if (e.target.id === 'find_pw_birthday') {
                document.getElementById('find_pw_phone_number').focus();
            } else if (e.target.id === 'find_pw_phone_number') {
                findPassword(e);
            }
        }
    }
```

</details>

<details>
<summary>UserController.java (findPassword)</summary>

```java
	// ** 비밀번호 찾기(재설정)
	@Autowired
	private JavaMailSender emailSender;
	
	@PostMapping("findPassword")
	public ResponseEntity<String> findPassword(@RequestBody User request) {
		User user = service.selectOne(request.getId());
		
		if (user.getId().equals(request.getId()) 
				&& user.getName().equals(request.getName())
				&& user.getBirthday().equals(request.getBirthday())
				&& user.getPhone_number().equals(request.getPhone_number())) {
			
			String randomPassword = RandomPasswordCreator.generateRandomPassword(8);
			
	        SimpleMailMessage message = new SimpleMailMessage();
	        message.setFrom("ajh975@naver.com");
	        message.setTo(request.getId());
	        message.setSubject(request.getName() + "님의 임시 비밀번호입니다.");
	        message.setText(randomPassword);
	        emailSender.send(message);
	        
	        System.out.println(randomPassword);
	        
	        service.passwordUpdate(passwordEncoder.encode(randomPassword), request.getId());

	        return new ResponseEntity<>("아이디(메일)로 임시 비밀번호가 발급되었습니다.", HttpStatus.OK);
		} else {			
	        return new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
		}
	}
```

</details>

### 📷 views
<details>
<summary>비밀번호 찾기 (기본)</summary>

![비밀번호 찾기](https://github.com/redswer/finalProject/blob/main/views/user/Findpass.png)

</details>

<details>
<summary>비밀번호 찾기 (유효성 검사)</summary>

![비밀번호 찾기](https://github.com/redswer/finalProject/blob/main/views/user/Findpass_valid_check.png)

</details>

<details>
<summary>비밀번호 찾기 (확인 버튼 활성화)</summary>

![비밀번호 찾기](https://github.com/redswer/finalProject/blob/main/views/user/Findpass_valid_check_complete.png)

</details>