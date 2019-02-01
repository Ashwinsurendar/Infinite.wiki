class test{
	void display() {
		int a=10;
		int b=15;
		System.out.println(a+b);
	}
	static void front() {
		 int c=10;
		 int d=15;
		System.out.println("25"+c);//inside static method i'm using not static data type
		
	}
}

public class example {
	public static void main(String[] args) {
			test.front();//calling directly using class name since static
			test obj=new test(); //created an object with class name
			obj.display(); //calling method with object created
			
		
	}
}