
//public class ifdemo {
//
//	public static void main(String[] args) {
//		int a=100;
//		System.out.println("Test started ");
//				if(a>80)
//				{
//					System.out.println("a is greater than 80");
//				}if(a<150)
//				{
//					System.out.println("a is Less than 150");
//				}
//				
//	System.out.println("Test Ended ");
//	}
//}
public class Bifdemo{
	int a=100;
	int b=150;
	
	public static void main(String[] args) { //eclipse IDE error try in diff class
		Bifdemo obj=new Bifdemo();
		
		if(obj.a>obj.b) {
			System.out.println("a is greater");
		}
		
		else {
		System.out.println("b is greater");
		}
		
		}
}
	
	
	

