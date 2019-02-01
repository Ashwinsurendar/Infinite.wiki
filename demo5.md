class student{
	int rollno;
	String name;
	static String College="IIT";
	student(int a,String b){
		rollno=a;
		name=b;
	}
	void display() {System.out.println(rollno+" "+name+" "+College);
}}

public class demo5 extends student {

	demo5(int a, String b) {
		super(a, b);
		// TODO Auto-generated constructor stub
	}

	public static void main(String[] args) {
		//student s1=new student(1,"ash");
		//s1.display();
		demo5 s2=new demo5(5,"kjh");
		s2.display();
		
	}

}

