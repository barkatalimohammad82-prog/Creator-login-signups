# Creator-login-signups
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Creator — Login</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<div class="auth-app">

  <div class="brand">
    <div class="logo">C</div>
    <h1>Creator</h1>
    <p>Creative Core</p>
  </div>

  <!-- LOGIN -->

  <div class="auth-box" id="loginBox">

    <h2>Welcome Back</h2>
    <p class="sub">Sign in to continue creating</p>

    <form onsubmit="login(event)">

      <label>Email</label>
      <input
        id="loginEmail"
        type="email"
        placeholder="Enter your email"
        required
      >

      <label>Password</label>

      <div class="password">
        <input
          id="loginPassword"
          type="password"
          placeholder="Enter password"
          required
        >

        <button
          type="button"
          onclick="togglePassword('loginPassword')">
          👁
        </button>
      </div>

      <div class="row">
        <label class="remember">
          <input type="checkbox">
          Remember me
        </label>

        <a href="#" onclick="forgotPassword()">
          Forgot password?
        </a>
      </div>

      <button class="main-btn" type="submit">
        Login
      </button>

    </form>

    <div class="divider">
      <span>OR</span>
    </div>

    <button class="social-btn">
      Continue with Google
    </button>

    <p class="switch">
      Don't have an account?
      <button onclick="showSignup()">Sign Up</button>
    </p>

  </div>


  <!-- SIGN UP -->

  <div class="auth-box hidden" id="signupBox">

    <h2>Create Account</h2>
    <p class="sub">Start your creative journey</p>

    <form onsubmit="signup(event)">

      <label>Creator Name</label>

      <input
        id="creatorName"
        type="text"
        placeholder="Enter creator name"
        required
      >

      <label>Email</label>

      <input
        id="signupEmail"
        type="email"
        placeholder="Enter your email"
        required
      >

      <label>Password</label>

      <div class="password">

        <input
          id="signupPassword"
          type="password"
          placeholder="Create password"
          required
          minlength="6"
        >

        <button
          type="button"
          onclick="togglePassword('signupPassword')">
          👁
        </button>

      </div>

      <label>Confirm Password</label>

      <input
        id="confirmPassword"
        type="password"
        placeholder="Confirm password"
        required
      >

      <label class="terms">
        <input type="checkbox" required>
        I agree to the Terms & Privacy Policy
      </label>

      <button class="main-btn" type="submit">
        Create Account
      </button>

    </form>

    <p class="switch">
      Already have an account?
      <button onclick="showLogin()">Login</button>
    </p>

  </div>

</div>

<script src="script.js"></script>

</body>
</html>
________________ style.css_____________
style.css/
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial,sans-serif;
}

body{
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;

  background:
    radial-gradient(
      circle at top,
      #182a68,
      #070b17 55%
    );

  color:white;
}

.auth-app{
  width:100%;
  max-width:430px;
  padding:25px;
}

/* BRAND */

.brand{
  text-align:center;
  margin-bottom:25px;
}

.logo{
  width:65px;
  height:65px;

  margin:auto;
  margin-bottom:10px;

  display:grid;
  place-items:center;

  border-radius:20px;

  font-size:32px;
  font-weight:bold;

  background:
    linear-gradient(
      135deg,
      #655cff,
      #00d9ff
    );

  box-shadow:
    0 0 30px #345bff;
}

.brand h1{
  font-size:30px;
}

.brand p{
  color:#8793b1;
  margin-top:5px;
  font-size:13px;
}

/* BOX */

.auth-box{
  padding:28px;

  background:
    rgba(14,21,40,.95);

  border:1px solid #2a3b61;

  border-radius:25px;

  box-shadow:
    0 20px 60px rgba(0,0,0,.4);

  backdrop-filter:blur(15px);
}

.hidden{
  display:none;
}

.auth-box h2{
  font-size:27px;
}

.sub{
  color:#8793b1;
  margin:8px 0 25px;
}

/* INPUT */

label{
  display:block;
  margin:15px 0 7px;
  font-size:13px;
  color:#b6c0d5;
}

input[type="email"],
input[type="text"],
input[type="password"]{
  width:100%;

  padding:14px;

  border-radius:13px;

  border:1px solid #2b3b5c;

  background:#090f20;

  color:white;

  outline:none;

  font-size:14px;
}

input:focus{
  border-color:#5cdcff;
  box-shadow:0 0 10px #123d58;
}

/* PASSWORD */

.password{
  display:flex;
  gap:7px;
}

.password input{
  flex:1;
}

.password button{
  width:45px;

  border:1px solid #2b3b5c;
  border-radius:13px;

  background:#10192d;
  color:white;

  cursor:pointer;
}

/* ROW */

.row{
  display:flex;
  align-items:center;
  justify-content:space-between;

  margin:18px 0;
}

.remember,
.terms{
  display:flex;
  align-items:center;
  gap:7px;

  margin:0;
}

.row a{
  color:#5bdcff;
  font-size:12px;
  text-decoration:none;
}

/* BUTTON */

.main-btn{
  width:100%;

  padding:15px;

  border:0;
  border-radius:14px;

  color:white;
  font-weight:bold;
  font-size:15px;

  background:
    linear-gradient(
      135deg,
      #615cff,
      #00cfff
    );

  cursor:pointer;

  box-shadow:
    0 8px 25px #142d72;
}

.main-btn:hover{
  transform:translateY(-1px);
}

/* DIVIDER */

.divider{
  display:flex;
  align-items:center;
  gap:10px;

  margin:22px 0;

  color:#687590;
  font-size:11px;
}

.divider:before,
.divider:after{
  content:"";
  height:1px;
  flex:1;
  background:#293755;
}

/* SOCIAL */

.social-btn{
  width:100%;
  padding:13px;

  border:1px solid #33435f;
  border-radius:13px;

  background:#111a2d;
  color:white;

  cursor:pointer;
}

/* SWITCH */

.switch{
  text-align:center;

  margin-top:22px;

  color:#8793b1;
  font-size:13px;
}

.switch button{
  border:0;
  background:none;

  color:#5bdcff;
  font-weight:bold;

  cursor:pointer;
}

.terms{
  font-size:12px;
  line-height:1.4;
}
___________script.js_____________

function showSignup(){

  document.getElementById("loginBox")
    .classList.add("hidden");

  document.getElementById("signupBox")
    .classList.remove("hidden");
}


function showLogin(){

  document.getElementById("signupBox")
    .classList.add("hidden");

  document.getElementById("loginBox")
    .classList.remove("hidden");
}


function togglePassword(id){

  const input =
    document.getElementById(id);

  input.type =
    input.type === "password"
      ? "text"
      : "password";
}


function signup(event){

  event.preventDefault();

  const name =
    document.getElementById(
      "creatorName"
    ).value.trim();

  const email =
    document.getElementById(
      "signupEmail"
    ).value.trim();

  const password =
    document.getElementById(
      "signupPassword"
    ).value;

  const confirm =
    document.getElementById(
      "confirmPassword"
    ).value;

  if(password !== confirm){

    alert("❌ Passwords do not match.");

    return;
  }

  /*
    Demo only.

    Real app:
    Firebase Authentication
    should be used here.
  */

  localStorage.setItem(
    "creatorName",
    name
  );

  localStorage.setItem(
    "creatorEmail",
    email
  );

  alert(
    "✅ Creator account created!"
  );

  showLogin();
}


function login(event){

  event.preventDefault();

  const email =
    document.getElementById(
      "loginEmail"
    ).value;

  /*
    Demo login.

    Connect Firebase Authentication
    here for real authentication.
  */

  alert(
    "✅ Login request received for " +
    email
  );
}


function forgotPassword(){

  const email =
    prompt(
      "Enter your Creator account email:"
    );

  if(email){

    alert(
      "Password reset request created for " +
      email
    );
  }
}
_____________ main.dark______________
import 'package:flutter/material.dart';

void main() {
  runApp(const CreatorApp());
}

class CreatorApp extends StatelessWidget {
  const CreatorApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Creator',
      theme: ThemeData.dark(),
      home: const LoginPage(),
    );
  }
}

class LoginPage extends StatefulWidget {
  const LoginPage({super.key});

  @override
  State<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {

  bool isSignup = false;
  bool hidePassword = true;

  final nameController =
      TextEditingController();

  final emailController =
      TextEditingController();

  final passwordController =
      TextEditingController();

  final confirmController =
      TextEditingController();

  void submit() {

    if (isSignup) {

      if (passwordController.text !=
          confirmController.text) {

        ScaffoldMessenger.of(context)
            .showSnackBar(
          const SnackBar(
            content:
                Text("Passwords do not match"),
          ),
        );

        return;
      }

      ScaffoldMessenger.of(context)
          .showSnackBar(
        const SnackBar(
          content:
              Text("Creator account created!"),
        ),
      );

    } else {

      ScaffoldMessenger.of(context)
          .showSnackBar(
        const SnackBar(
          content:
              Text("Login successful"),
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {

    return Scaffold(

      backgroundColor:
          const Color(0xff070b17),

      body: SafeArea(

        child: Center(

          child: SingleChildScrollView(

            padding:
                const EdgeInsets.all(24),

            child: Column(

              children: [

                Container(
                  width: 70,
                  height: 70,

                  decoration:
                      BoxDecoration(
                    borderRadius:
                        BorderRadius.circular(20),

                    gradient:
                        const LinearGradient(
                      colors: [
                        Color(0xff655cff),
                        Color(0xff00d9ff),
                      ],
                    ),
                  ),

                  child: const Center(
                    child: Text(
                      "C",
                      style: TextStyle(
                        fontSize: 34,
                        fontWeight:
                            FontWeight.bold,
                      ),
                    ),
                  ),
                ),

                const SizedBox(height: 12),

                const Text(
                  "Creator",
                  style: TextStyle(
                    fontSize: 30,
                    fontWeight:
                        FontWeight.bold,
                  ),
                ),

                const Text(
                  "Creative Core",
                  style: TextStyle(
                    color: Colors.blueGrey,
                  ),
                ),

                const SizedBox(height: 30),

                Container(

                  padding:
                      const EdgeInsets.all(24),

                  decoration:
                      BoxDecoration(
                    color:
                        const Color(0xff0e1528),

                    borderRadius:
                        BorderRadius.circular(25),

                    border:
                        Border.all(
                      color:
                          const Color(0xff2a3b61),
                    ),
                  ),

                  child: Column(

                    crossAxisAlignment:
                        CrossAxisAlignment.start,

                    children: [

                      Text(
                        isSignup
                            ? "Create Account"
                            : "Welcome Back",

                        style:
                            const TextStyle(
                          fontSize: 26,
                          fontWeight:
                              FontWeight.bold,
                        ),
                      ),

                      const SizedBox(height: 8),

                      Text(
                        isSignup
                            ? "Start your creative journey"
                            : "Sign in to continue creating",

                        style:
                            const TextStyle(
                          color:
                              Colors.blueGrey,
                        ),
                      ),

                      const SizedBox(height: 25),

                      if (isSignup) ...[

                        _field(
                          "Creator Name",
                          nameController,
                          false,
                        ),

                        const SizedBox(height: 15),
                      ],

                      _field(
                        "Email",
                        emailController,
                        false,
                      ),

                      const SizedBox(height: 15),

                      _field(
                        "Password",
                        passwordController,
                        true,
                      ),

                      if (isSignup) ...[

                        const SizedBox(height: 15),

                        _field(
                          "Confirm Password",
                          confirmController,
                          true,
                        ),
                      ],

                      const SizedBox(height: 22),

                      SizedBox(
                        width: double.infinity,

                        child: ElevatedButton(
                          onPressed: submit,

                          style:
                              ElevatedButton.styleFrom(
                            padding:
                                const EdgeInsets.all(15),

                            backgroundColor:
                                const Color(
                              0xff555cff,
                            ),

                            shape:
                                RoundedRectangleBorder(
                              borderRadius:
                                  BorderRadius.circular(
                                14,
                              ),
                            ),
                          ),

                          child: Text(
                            isSignup
                                ? "Create Account"
                                : "Login",
                          ),
                        ),
                      ),

                      const SizedBox(height: 20),

                      Center(
                        child: TextButton(
                          onPressed: () {

                            setState(() {
                              isSignup =
                                  !isSignup;
                            });
                          },

                          child: Text(
                            isSignup
                                ? "Already have an account? Login"
                                : "Don't have an account? Sign Up",
                          ),
                        ),
                      ),
                    ],
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }

  Widget _field(
    String label,
    TextEditingController controller,
    bool password,
  ) {

    return TextField(

      controller: controller,

      obscureText:
          password ? hidePassword : false,

      decoration:
          InputDecoration(

        labelText: label,

        filled: true,

        fillColor:
            const Color(0xff090f20),

        border:
            OutlineInputBorder(
          borderRadius:
              BorderRadius.circular(13),
        ),

        suffixIcon: password
            ? IconButton(
                icon: Icon(
                  hidePassword
                      ? Icons.visibility
                      : Icons.visibility_off,
                ),

                onPressed: () {

                  setState(() {
                    hidePassword =
                        !hidePassword;
                  });
                },
              )
            : null,
      ),
    );
  }
}
