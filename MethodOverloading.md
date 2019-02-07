//Also called as compile time polymorphism
//Types
	//No of params
	//Sequence of parms
//package MethodOverloading;
//
//public class Example1 {
//	public void display(int k) {
//		System.out.println("int k");
//	}
//public void display(int k, int j) {
//	System.out.println("(int k, int j-No of parms overloading)");
//	}
//public void display(String k) {
//	System.out.println("String k-Sequence of parms overlading");
//}
//	public static void main(String[] args) {
//		Example1 s=new Example1();
//		s.display(5);
//		s.display("name");
//		s.display(7, 8);
//
//	}
//
//}

package MethodOverloading;

public class Example1 {
	public void calculateArea(int l) {
		System.out.println(l);
	}
public void calculateArea(int l,int h) {
	System.out.println(l+" "+h);
//	this.calculateArea(5);
	}
public void calculateArea(int l,int h,int w) {
	System.out.println(l+" "+h+" "+w);
//	this.calculateArea(2, 3);
}
public static void main(String[] args) {
	Example1 s=new Example1();
//	s.calculateArea(20);
//	s.calculateArea(20, 25);
	s.calculateArea(20, 34, 12);
}
}
//--------------------------------------------------------------------------------------------------------------
package MethodOverloading;

public class Example2 {

	public static void main(String[] args) {
	Example1 s=new Example1();
	s.calculateArea(5);
	s.calculateArea(5,10);
	s.calculateArea(5,10,15);
	}

}
//--------------------------------------------------------------------------------------------------------------
package MethodOverloading;

public class Example3 {
public void add(int i,int j) {
	System.out.println("int i,int j");
}
public void add(double i, double j) {
	System.out.println("double i, double j");
}
public void add() {
	System.out.println("Odidu");
}
	public static void main(String[] args) {
		
		Example3 s=new Example3();
		s.add();
		s.add(1.2, 2);// double accept integer,float,long values 
		s.add(2, 4);
	}

}
//--------------------------------------------------------------------------------------------------------------
//Different return types

package MethodOverloading;

public class Example4 {

	public void test() {
		System.out.println("Hello");
	}

	public int test(int i) {
		return i;
	}

	public boolean test(String flag) {
		if (flag.contains("test")) {
			return true;
		} else {
			return false;
		}
	}

	public static void main(String[] args) {
		Example4 s=new Example4();
		s.test();
		s.test("test");
		System.out.println(s.test(3));
	}

}
//--------------------------------------------------------------------------------------------------------------
//package MethodOverloading;
//
//public class Example5 {
//
//	public static void main(String[] args) {
//		System.out.println("main(String[] args)");//only this method is being called
//		Example5.main(5);
//		Example5.main("name");
//	}
//	public static void main(String args) {
//		System.out.println("main(String args)");
//		
//	}
//	public static void main(int args) {
//		System.out.println("main(int args)");
//	}
//
//}

//Data promotion
//package MethodOverloading;
//
//public class Example5 {
//// byte<short<int<long<float<double
//	public static void main1(long a, long b) {
//		System.out.println("main1(long a, long b)");
//	}
//
//	public static void main1(double a, double b) {
//		System.out.println("main1(double a, double b)");
//	}
//	
//	public static void main1(float a, float b) {
//		System.out.println("main1(float a, float b)");
//	}
//
//	public static void main(String[] args) {
//		Example5.main1(20, 30);
//		Example5.main1(20.1, 30.2);//though it's float double wil be called
//		Example5.main1(20.123232f, 30.2f);//float will be called since f is explicitly specified
//	}
//
//}

package MethodOverloading;

public class Example5 {
	public void sum (int a, double b) {
		System.out.println("sum (int a, double b)");
	}
public void sum (double b,int a) {
		System.out.println("sum (double b,int a)");
	}
public static void main(String[] args) {
	Example5 s=new Example5();
	s.sum(3, 4.5555);
	s.sum(4.3434, 5);
	//s.sum(4, 5); //ambiguous value is accepted by both methods and happens ambiguity
}
}



