Default-visible to package. no access modifiers needed
Public-world need to import pkg 1 to access its cls in pkg2
Private-only within class only
Protected-all package and sub classes, class and interface cannot be protected

package AccessModifier;

public class modifier {
	int i = 10;
	public int j = 20;
	protected int k = 30;
	private int l = 40;

	public void test1() {
		System.out.println("public_method");

	}

	private void test2() {
		System.out.println("private_method");

	}

	void test3() {
		System.out.println("default_method");

	}

	protected void test4() {
		System.out.println("protected_method");

	}

//	public static void main(String[] args) {
//		modifier s = new modifier();
//		s.test1();
//		s.test2();
//		s.test3();
//		s.test4();
//		System.out.println(s.i);
//		System.out.println(s.j);
//		System.out.println(s.k);
//		System.out.println(s.l);
//	}
}
//-------------------------------------------------------------------------------------------


package AccessModifier;

public class modifier1 {

	public static void main(String[] args) {
		modifier s=new modifier();
		s.test1();
		s.test3();// test 2 and variable l cannot be accessed since they are private
		s.test4();
		System.out.println(s.i);
		System.out.println(s.j);
		System.out.println(s.k);
		

	}

}

//-------------------------------------------------------------------------------------------

package AccessModifier1;

import AccessModifier.modifier;// if diff package import class-only we can access public

public class modifier2 {

	public static void main(String[] args) {
		modifier s=new modifier();// object to be created for imported class if no extends is used
		s.test1();
		System.out.println(s.j);
		

	}

}


//-------------------------------------------------------------------------------------------
package AccessModifier1;

import AccessModifier.modifier;

public class modifier3 extends modifier { // modifier is parent class and modifier 3 is sub class

	public static void main(String[] args) {
		modifier3 s = new modifier3();// object to be created for child class if extends keyword is used
		s.test1();
		s.test4();
		System.out.println(s.j);
		System.out.println(s.k);
		modifier s1 = new modifier();
		s1.test1();
		System.out.println(s1.j);

	}

}


//-------------------------------------------------------------------------------------------