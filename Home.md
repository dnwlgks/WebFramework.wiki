처음 index에서 home이라는 웹 서블릿으로 parameter 값인 login과 register를 보냅니다.
if(action.equals("login"))
			page = "/view/loginform.jsp";
		else if(action.equals("register"))
			page = "/view/registerform.jsp";
		else
			page = "/view/error.jsp";
이 문장으로 parameter 값을 받아
RequestDispatcher disatcher = request.getRequestDispatcher(page);
		disatcher.forward(request, response);
	
 이 문장으로 연동된 jsp에 request를 보낸 뒤에 response로 연동된 jsp로 이동 하게 됩니다.
  로그인 form에 오게 되면 view로 아이디와 비밀번호를 받게 되고 입력 받은 값은 parameter로
Dologin 자바 페이지에 넣겨 받게 됩니다. 후에 doPost{}나 doGet{}을 수행하는데 이는 임의 대로
사용자가 정하는 것이므로 저는 doPost를 사용 하겠습니다. 해당 parameter 값을 전달 받고  인자

CustomerService service = (CustomerService)CustomerService.getInstance();
		Customer customer = service.login(id,password);

이 문장으로 값을 저장 한 후에 CustomerService 객체를 이용하여 해당 값이 맞는지를 확인 합니다.
if (customer == null){
			page = "/view/loginfail.jsp";
			request.setAttribute("customer", id);
		}
		else{
			page = "/view/loginSuccess.jsp";
			request.setAttribute("customer", customer);
		}
위 문장과 같은 반식으로 loginSuccess jsp과 loginfail jsp로 이동하여 결과를 나타냅니다.

index jsp에서 register로 parameter 값을 받을 경우 Doregister 로 이동하고
위와 같은 방식으로 doPost를 수행합니다. 아이디,페스워드.네임,성별,이메일을 parameter값으로 받으면

CustomerService service = (CustomerService)CustomerService.getInstance();
		service.addCustomer(new Customer(id,password,name,gender,email));
		Customer customer = service.login(id,password);
이 문장으로 새로운 Customer객체를 만들고 저장 해줍니다.
그후
request.setAttribute("Rcustomer", customer);
		page = "/view/registerSuccess.jsp";
문장으로 회원 가입 성공jsp로 이동 시켜줍니다. 그리고 회원가입 성공에서는 받은 값을 인자로 받아
페이지에 테이블 형식으로 뿌려주게 됩니다. 



 