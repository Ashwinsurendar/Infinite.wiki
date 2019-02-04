
public class defconstr {
	int id; 
	String clg;
	int x;
	String y;
	
	defconstr(int w,String z)
	{
		x=w;
		y=z;
		System.out.println(x+" "+y);
	}
	
	//String name;  
	//method to display the value of id and name  
	void display(int i,String cl)
	{
		clg=cl;
		id=i;
		System.out.println(id+" "+clg);
	}
	
	
//	 defconstr()
//	{
//		String url="testdemo.com";
//		
//		System.out.println(url);
//	}
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		//defconstr obj=new defconstr(1,"ash");
		defconstr obj=new defconstr(11,"test");// we are passing params wile creating object in cons
		defconstr obj1=new defconstr(74,"pop");
		System.out.println("test success");
		obj.display(001, "MIT");
		obj.display(58, "testpop");// we are passing value in method
		
		
		//defconstr obj1=new defconstr(1,5);
	}

	
//	defconstr(int d, int e)
//	{
//		int p=d+e;
//		System.out.println(p);
//		System.out.println("default constructor");
//	}
}
