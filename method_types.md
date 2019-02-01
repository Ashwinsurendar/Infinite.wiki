
class dev{
	
	 void display ()
	 {
		 System.out.println("test demo");
	 }
	 
	  static void test()
	 {
		 System.out.println("test demo");
		 
	 }
	 
	  
}

public class method_types {

	public static void main(String[] args) {
		dev obj=new dev();
		obj.display();
		obj.test();
		method_types obj2=new method_types();
		
		
		dev.test();
		
		System.out.println(dtest.x);
		dtest obj3=new dtest();
		System.out.println(obj3.d);
		
		
	}

}
class dtest{
	
	static int  x=10; // static datatype
	String d="test"; //non static datatype
	
	
}