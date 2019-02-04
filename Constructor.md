//Java Program to create and call a default constructor  
/*class Bike1{  
//creating a default constructor  
Bike1(){System.out.println("Bike is created");}  
//main method  
public static void main(String args[]){  
//calling a default constructor  
Bike1 b=new Bike1();  
}  
} 

class Guys{
int rollno;
String Studentname;
static String College="Anna_University";

Guys(int r, String n){
	rollno=r;
	Studentname=n;
}
void display() {
	System.out.println(rollno+" "+Studentname+" "+College);
}
}
public class demo10{
	public static void main(String[] args) {
		Guys s1=new Guys(001,"ash");
		Guys s2=new Guys(002,"yash");
		s1.display();
		s2.display();
		
	}
}
*/
class Student3{  
int id;
String name;
static String College="IIT";
Student3(int a, String n){
	id=a;
	name=n;
}
void display() {
	System.out.println(id+" "+name+" "+College);
}
}
public class Constructor{
	public static void main(String[] args) {
		Student3 s1=new Student3(001,"ash");
		Student3 s2=new Student3(002,"yash");
		s1.display();
		s2.display();
	}
}
