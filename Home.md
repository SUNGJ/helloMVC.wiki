Welcome to the helloMVC wiki!

# Model
~~~
package model;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
@AllArgsConstructor
// lombok을 사용하여 편리하게 Getter, Setter, Constructor를 만들어 준다.

public class Customer {

	
	private String id;
	private String password;
	private String name;
	private String gender;
	private String email;	
	// 멤버변수
}
~~~
# View
~~~
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
<title>Insert title here</title>
</head>
<body>
	This is a error page.
	<p>
		<a href="/helloMVC/index.jsp"> try again</a>
	</p>
</body>
</html>
~~~
~~~
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
<title>Insert title here</title>
</head>
<body>
	<%-- JSP Expression Language --%>
	<h1>Login Failed: ${id} is not present </h1> <%-- request객체에 저장된 id값 불러오기 --%>
	<p>
		<a href="/helloMVC/index.jsp"> go to home page</a>
	</p>
</body>
</html>
~~~
~~~
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Login Page</title>
</head>

<style>
div.ex {
	text-align: center;
	width: 35%;
	padding: 10px;
	border: 5px solid grey;
	margin: 20px;
}
</style>
<body>
	<h1>Login Form</h1>
	<div class="ex">

		<form action="/helloMVC/doLogin" method="post">
			<table cellpadding="5">
				<tr>
					<td>아이디</td>
					<td><input type="text" name="id" /></td>
				</tr>
				<tr>
					<td>비밀번호</td>
					<td><input type="password" name="password" /></td>
				</tr>
				<tr>
					<td></td>
					<td><input type="submit" value="login" /></td>
				</tr>
			</table>
		</form></body>
</html>
~~~
~~~
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
    
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
<title>Insert title here</title>
</head>
<body>
	<%-- JSP Expression Language --%>
	<h1> ${customer.name} logged in successfully.</h1> <%-- request객체에 저장 된 customer객체의 name 값 불러오기 --%>
	<p>
		<a href="/helloMVC/index.jsp"> go to home page</a>
	</p>
</body>
</html>
~~~
~~~
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
<title>Insert title here</title>
</head>

<style>
div.ex {
	text-align: center;
	width: 35%;
	padding: 10px;
	border: 5px solid grey;
	margin: 20px;
}
</style>
<body>
	<h1>Login Form</h1>
	<div class="ex">

		<form action="/helloMVC/doRegister" method="post"> <%-- action값 doRegister 페이지로 지정한다. post방식을 사용한다. --%> 
			<table cellpadding="5">
				<tr>
					<td colspan=2><b>Enter Information Here</b></td>
				</tr>
				<tr>
					<td>아이디</td>
					<td><input type="text" name="id" /></td>
				</tr>
				<tr>
					<td>비밀번호</td>
					<td><input type="password" name="password" /></td>
				</tr>
				<tr>
					<td>이름</td>
					<td><input type="text" name="name" /></td>
				</tr>
				<tr>
					<td>성별</td>
					<td><input type="radio" name="gender" value="male"/>남자
					<input type="radio" name="gender" value="female"/>여자</td>
					
				</tr>
				<tr>
					<td>이메일</td>
					<td><input type="text" name="email" /></td>
				</tr>
				<tr>
					<td></td>
					<td><input type="submit" value="register" /></td>
				</tr>
			</table>
		</form></body>
</html>
~~~
~~~
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
<title>Insert title here</title>
</head>
<body>
	<%-- JSP Expression Language --%>
	<h1> You registered successfully.</h1>
	<p>
	<ul>
	<li>id: ${customer.id} </li>
	<li>password: ${customer.password} </li>
	<li>gender: ${customer.gender} </li>
	<li>Name: ${customer.name} </li>
	<li>Email: ${customer.email} </li> <%-- request객체에 저장 된 customer객체의 정보를 불러온다. --%>
	</ul>
		<a href="/helloMVC/index.jsp"> go to home page</a>
	</p>
</body>
</html>
~~~
# controller
~~~
package controller;

import java.io.IOException;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import model.Customer;
import service.CustomerService;

@WebServlet("/doRegister")
public class DoRegister extends HttpServlet {
	private static final long serialVersionUID = 1L;
    
    /**
     * @see HttpServlet#HttpServlet()
     */
    public DoRegister() {
        super();
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String id = request.getParameter("id"); 
		String password = request.getParameter("password");
		String name = request.getParameter("name");
		String gender = request.getParameter("gender");
		String email = request.getParameter("email");
		// 사용자가 입력한 정보를 받아온다.
		
		CustomerService service = (CustomerService) CustomerService.getInstance(); // CustomerService 객체인 service에 getInstance를 사용해서 객체를 받는다.
		
		Customer customer = new Customer(id,password,name,gender,email); // 사용자가 입력한 정보에 따른 customer 객체를 만든다.
		service.addCustomer(customer); // customer를 service에 저장한다.
		request.setAttribute("customer", customer); // request객체에 customer 저장한다.
		
		
		String page;

		page ="/view/registerSuccess.jsp"; // registerSuccess.jsp로 페이지를 지정한다. 
	
		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response); // 지정된 페이지로 보낸다.
		
		
		
	}
}
~~~
~~~
package controller;

import java.io.IOException;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class Home
 */
@WebServlet("/home") // 서블릿매핑으로 프로젝트 실행 시 URL 간단하게 localhost:8080/파일명으로 나오게 한다.
public class Home extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public Home() {
        super();
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	
		String action = request.getParameter("action"); // action의 값을 저장한다.
	
		String page = null; 
		
		if(action.equals("login")) //action의 값이 login이면 loginForm.jsp로 지정한다.
			page = "/view/loginForm.jsp"; 
		else if(action.equals("register")) // action의 값이 register이면 registerForm.jsp로 지정한다.
			page = "/view/registerForm.jsp";
		else
			page = "/view/error.jsp"; // 둘 다 아니면 error.jsp로 지정한다.
		
		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response); // 지정된 페이지를 불러온다.
	}

}
~~~

~~~
package controller;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import model.Customer;
import service.CustomerService;

/**
 * Servlet implementation class DoLogin
 */
@WebServlet("/doLogin") // 서블릿매핑 
public class DoLogin extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public DoLogin() {
        super();
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		String id = request.getParameter("id"); // 사용자가 입력한 id 값을 받아온다.
		String password = request.getParameter("password"); // 사용자가 입력한 password 값을 받아온다.
		
		CustomerService service = (CustomerService) CustomerService.getInstance(); // CustomerService객체 service에 getInstance메소드를 사용하여 static객체 받기
		Customer customer = service.login(id, password); // 사용자가 입력한 id, password 값을 login메소드로 보내서 일치하는 회원이 있으면 customer를 return한다. 
		request.setAttribute("customer", customer); // request객체에 customer를 저장한다.
				
		String page;
		if(customer == null){ //일치하는 회원이 없을 경우 loginFail.jsp로 페이지 지정한다.
			page ="/view/loginFail.jsp";
			request.setAttribute("id", id); // request객체에 사용자가 입력한 id값을 저장한다.
		}
		else {
			page ="/view/loginSuccess.jsp"; // 일치하는 회원이 있을 경우 loginSuccess.jsp로 페이지를 지정한다.
			request.setAttribute("customer", customer); // request객체에 customer객체를 저장한다.
		}
		
		RequestDispatcher dispatcher = request.getRequestDispatcher(page); // 
		dispatcher.forward(request, response); // 지정한 페이지로 보낸다.
	}

}
~~~
# Service
~~~
package service;

import java.util.HashMap;
import java.util.Map;

import model.Customer;

public class CustomerService {
	
	private Map<String, Customer> customers; // key와 value를 저장하는 Map형의 자료구조인  customers생성
	
	//singleton 객체가 하나만 존재하여 공유하기 위한 방식
	private static final CustomerService instance = new CustomerService(); // 변경되지 않고 단 하나만 존재하는 CustomerService객체 생성
	
	private CustomerService() {
		customers = new HashMap<String, Customer>();
	} // HashMap 객체 생성한다.
	
	public static CustomerService getInstance() {
		return instance;
	} // 공유하기 위한 객체 리턴
	
	public void addCustomer(Customer customer) {
		customers.put(customer.getId(), customer);
	} // customers에 id와 Customer객체 저장
	
	public Customer findCustomer(String id){
		if(id != null)
			return(customers.get(id.toLowerCase())); // customers 중 사용자가 입력한 id와 같은 id를 가진 객체리턴
		else 
			return null; //만약 받은 아이디 값이 null이라면 null값 리턴
	}
	
	public Customer login(String id, String password) {
		// TODO Auto-generated method stub
		Customer customer = findCustomer(id.toLowerCase()); // findCustomer메소드를 이용하여  리턴 된 객체를 받는다.
		if(customer != null){
			if(password.equals(customer.getPassword())){  
				return customer; // 리턴 된 객체와 password 값이 같으면 customer를 리턴한다.
			}
			else return null; // 만약 리턴 된 객체와 password 값이 다르면 null값을 리턴한다.
		}
		else return null; // 일치하는 객체가 없다면 null값을 리턴한다.
	}
}
~~~
