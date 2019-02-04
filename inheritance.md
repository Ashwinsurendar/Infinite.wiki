/*class student{
	int rollno;
	String name;
	static String College="IIT";
	student(int a,String b){
		rollno=a;
		name=b;
	}
	void display() {
		System.out.println(rollno+" "+name+" "+College);
}
	}

public class demo5 extends student {

	demo5(int a, String b) {
		super(a, b);
		}

public static void main(String[] args) {
		student s1=new student(1,"ash");
		demo5 s2=new demo5(5,"yash");
		s1.display();
		s2.display();
		}
}*/

class student{
	int id;
	String name;
	static String College="IIT";
	student(int a,String b){
		id=a;
		name=b;
	}
	void display() {
	System.out.println(id+" "+name+" "+College);
	}
}
public class inheritance extends student {
	inheritance(int a,String b){
	super(a,b);
	}
	public static void main(String[] args) {
		student s1=new student(001,"ash");
		inheritance s2=new inheritance(002,"yash");
		s1.display();
		s2.display();
	}
}
