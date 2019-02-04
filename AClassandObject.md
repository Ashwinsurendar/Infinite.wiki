
public class AClassandObject {
	int a=10;
	int b=15;
	int c=a+b;
	static String d="below";
	
	public static void main(String[] args) {
	AClassandObject obj=new AClassandObject();
	System.out.println(obj.c);	
	System.out.println(obj.a+2+obj.b);
	String that=d+" this";
	System.out.println(that);
	AClassandObject.stream();
	}
	
	public static void stream(){
		int x=20;
		int y=25;
	int z=y-x;
	System.out.println(z);
	}
	
}