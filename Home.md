# Youtube 
https://youtu.be/1zrAlh3j7Dw

# Main 
```java


public class assignment1 {

	public static void main(String[] args) throws InterruptedException {
		
		double [] eflist = {0,0,0,0,0,0,0,0};
		double AP = 0;  //ActorPoint
		double UC = 0; //Use Case
		double UUCP = 0; //Unadjusted Use Case Point
		double TF = 0; //Technical factor
		double TCF = 0; // Technical Complexity Factor
		double SzUC = 0; // Size of the software (use case)
		double EF = 0; // Experience Factors 
		double UCP = 0; // Use case point 
		double MH = 0; // Man-hour (calculate using ucp)
		double ER = 0; //Effort Rate
		
		//create thread 
		ActorPoints ap1 = new ActorPoints();
		Thread t1 = new Thread(ap1);
		UseCase uc1 = new UseCase();
		Thread t2 = new Thread(uc1);
		TechnicalFactor tf1 = new TechnicalFactor();
		Thread t3 = new Thread(tf1);
		ExperienceFactors ef1 = new ExperienceFactors();
		Thread t4 = new Thread(ef1);
		
		//thread start 
		t1.start();
		
			try {
				t1.join();
			} catch (InterruptedException e) {
				
				e.printStackTrace();
			}
		
		
		t2.start();
		
			try {
				t2.join();
			} catch (InterruptedException e) {
				
				e.printStackTrace();
			}
	
		
		t3.start();
		
			try {
				t3.join();
			} catch (InterruptedException e) {
				
				e.printStackTrace();
			}
		
		
		t4.start();
		
			try {
				t4.join();
			} catch (InterruptedException e) {
				
				e.printStackTrace();
			}
		eflist = ef1.getEFlist();
			
		ERCal er1 = new ERCal(eflist);
		Thread t5 = new Thread(er1);
		
		t5.start();
		
		try {
			t5.join();
		} catch (InterruptedException e) {
			
			e.printStackTrace();
		}
		System.out.println(er1.getER());
		
		
		//Calculate software effort 
		AP = ap1.getAP();
		UC = uc1.getUC();
		TF = tf1.getTF();
		EF = ef1.getEF(); 
		ER = er1.getER();
		UUCP = AP + UC;
		TCF = (0.01 * TF) + 0.6 ;
		SzUC = UUCP * TCF;
		EF = (-0.03 *EF) + 1.4 ;
		UCP = SzUC * EF ;
		MH = ER * UCP; 
		
		//display result
		System.out.println("Result**************************************************************" );
		System.out.printf("%35s : %.2f \n","Unadjusted Use Case Point", UUCP);
		System.out.printf("%35s : %.2f \n","Technical Complexity Factor", TCF);
		System.out.printf("%35s : %.2f \n","Size of the software", SzUC);
		System.out.printf("%35s : %.2f \n","Experience Factors ", EF);
		System.out.printf("%35s : %.2f \n","Use case point ",UCP);
		if (ER ==0)
			System.out.println("\n* this project is at significant risk of failure with this team.");
		else
			System.out.printf("%35s : %.2f \n","Man-hour ", MH );
	}

}

```
# Action Point
```java
import java.util.Scanner;

public class ActorPoints implements Runnable {
	
	int [] aplist= {0,0,0};
	int [] totalaplist= {0,0,0};
	double ap;
	
	public ActorPoints ( ) {
		
		this.aplist = aplist;
		this.ap = ap;
	}
	


	@Override
	public void run() {
		boolean done = false;
		Scanner option = new Scanner (System.in);
		ErrorCheck c1= new ErrorCheck();
		do {
			
			System.out.println("\n"+" Weighting Actors for Complexity ");
			System.out.println("******************************************************************************"+"\n" );
			System.out.println("-----------------------------------------------------------------------------");
			System.out.printf("|%4s|%15s |%40s |%10s |\n","No.","Actor type  ","Description               ","Qnty   ");
			System.out.println("-----------------------------------------------------------------------------");
			System.out.printf("|%-4s|%-15s |%-40s |%-10d |\n","1.","Simple","Defind API", aplist[0]);
			System.out.printf("|%-4s|%-15s |%-40s |%-10d |\n","2.","Average","Interactive or Protocal driven interface", aplist[1]);
			System.out.printf("|%-4s|%-15s |%-40s |%-10d |\n","3.","Complex","Graphical User Interface ",aplist[2]);
			System.out.println("-----------------------------------------------------------------------------");
			System.out.println("\n"+"******************************************************************************"+"\n" );
			System.out.println("1. Please enter numberof row you want to change the quantity"+"\n"+"2. insert \"d\" after you are done \n");
			System.out.print(">>");
			
			String ans = option.nextLine();
			
			switch (ans) {
			
			
					case "1":
					System.out.println("Please enter the quantity.");
					System.out.print(">>");
					aplist[0]= c1.Check1();
					totalaplist[0]= aplist[0] * 1;
					break;
				
				case "2":
					System.out.println("Please enter the quantity.");
					System.out.print(">>");
					aplist[1]= c1.Check1();
					//option.nextLine();
					totalaplist[1]= aplist[1] * 2;
					break;
					
				case "3":
					System.out.println("Please enter the quantity.");
					System.out.print(">>");
					aplist[2]= c1.Check1();
					//option.nextLine();
					totalaplist[2]= aplist[2] * 3;
					break;
					
				case "d":
					done = true;
					break;
				
					
				default :
					System.out.print("please try again"+"\n");
					break;
					
			}
						
		} while (done == false);
		
		for (int i : totalaplist)
		    ap += i;
		
		
		
	}
	
	public double getAP() {
		return ap;
	}
	
	
	
}

```
# Use Case
```java
import java.util.Scanner;

public class UseCase implements Runnable {
	
	int [] uclist= {0,0,0};;
	int [] totaluclist = {0,0,0};
	double uc;


	public UseCase() {
		
		this.uclist = uclist;
		this.uc = uc;
	}


	@Override
	public void run() {
		Scanner option = new Scanner (System.in);
		boolean done = false;
		ErrorCheck c1= new ErrorCheck();
		do {
				
				System.out.println("\n"+" Weighting Use Cases for Complexity  ");
				System.out.println("******************************************************************************"+"\n" );
				System.out.println("-----------------------------------------------------------------------------");
				System.out.printf("|%4s|%15s |%40s |%10s |\n","No.","Actor type  ","Description               ","Qnty   ");
				System.out.println("-----------------------------------------------------------------------------");
				System.out.printf("|%-4s|%-15s |%-40s |%-10d |\n","1.","Simple","3 or fewer transactions",uclist[0]);
				System.out.printf("|%-4s|%-15s |%-40s |%-10d |\n","2.","Average","4 to 7 transactions",uclist[1]);
				System.out.printf("|%-4s|%-15s |%-40s |%-10d |\n","3.","Complex","Greater than 7 transactions ",uclist[2]);
				System.out.println("-----------------------------------------------------------------------------");
				System.out.println("\n"+"******************************************************************************"+"\n" );
				System.out.println("1. Please enter numberof row you want to change the quantity"+"\n"+"2. insert \"d\" after you are done.\n");
				System.out.print(">>");
				
				String ans = option.nextLine();					
				
				switch (ans){
					case "1":
						System.out.println("Please enter the quantity.");
						System.out.print(">>");
						uclist[0] = c1.Check1();
						//option.nextLine();	
						totaluclist [0] = uclist[0] * 5;
						break;
					
					case "2":
						System.out.println("Please enter the quantity.");
						System.out.print(">>");
						uclist[1] = c1.Check1();
						//option.nextLine();	
						totaluclist [1] = uclist[1] * 10;
						break;
						
					case "3":
						System.out.println("Please enter the quantity.");
						System.out.print(">>");
						uclist[2] = c1.Check1();
						//option.nextLine();	
						totaluclist [2] = uclist[2] * 15;
						break;
						
					case "d":
						done = true;

						break;
						
						
					default :
						System.out.print("please try again"+"\n");
						break;
						
				}				
				
		} while (done == false);
		
		for (int i : totaluclist)
		    uc += i;
		
		
		
	}
	
	public double getUC() {
		return uc;
	
	}
	


}

```
# Technical Factor
```java
import java.util.Scanner;

public class TechnicalFactor implements Runnable{
	
	int [] tflist= {0,0,0,0,0,0,0,0,0,0,0,0,0};
	double [] totaltflist = {0,0,0,0,0,0,0,0,0,0,0,0,0};
	double tf;

	public  TechnicalFactor() {
		this.tflist = tflist;
		this.tf = tf;
	}

	@Override
	public void run() {
		Scanner option = new Scanner (System.in);
		boolean done = false;
		ErrorCheck2 c1= new ErrorCheck2();
		do {
		
				System.out.println("\n"+" Weighting Technical Factors  ");
				System.out.println("***************************************************************************"+"\n" );
				System.out.println("---------------------------------------------------------------------------");
				System.out.printf("|%4s|%50s |%10s |\n","No.","Factor Description                "," Project Rating");
				System.out.println("----------------------------------------------------------------------------");
				System.out.printf("|%-4s|%-50s |%-15d |\n","1.","Must have a distributed solution",tflist[0]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","2.","Must respond tospecific performance objectives",tflist[1]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","3.","Must meet end-user efficieny desires",tflist[2]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","4.","Complex internal processing",tflist[3]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","5.","Code must be reuseable",tflist[4]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","6.","Must be easy to install",tflist[5]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","7.","Musr be easy to use",tflist[6]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","8.","Must be portable",tflist[7]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","9.","Must be easy to change ",tflist[8]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","10.","Must allow concurrent users",tflist[9]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","11.","Includes special security features",tflist[10]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","12.","Must provide direct access for #rd parties",tflist[11]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","13.","Requires special user training facilities",tflist[12]);
				System.out.println("---------------------------------------------------------------------------");
				
				System.out.println("\n"+"***************************************************************************"+"\n" );
				System.out.println("1. Please enter numberof row you want to change the Project Rating"+"\n"+"2. rate each factor from 0 to 5. A rating of 0 means the factor is \n   irrelevant for this project, 5 means it is essential \n"+"3. insert \"d\" after you are done. ");
				System.out.print("\n>>");
				
				String ans = option.nextLine();
				

				switch (ans){
					case "1":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[0]=c1.Check2();
						//option.nextLine();	
						totaltflist [0] = tflist[0] * 2;
						break;
					
					case "2":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[1]=c1.Check2();
						//option.nextLine();	
						totaltflist [1]= tflist[1]* 1;
						break;
						
					case "3":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[2]=c1.Check2();
						//option.nextLine();	
						totaltflist [2]= tflist[2]* 1;
						break;
						
					case "4":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[3]=c1.Check2();
						//option.nextLine();	
						totaltflist [3]= tflist[3] * 1;
						break;
						
					case "5":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[4]=c1.Check2();;
						//option.nextLine();	
						totaltflist [4]= tflist[4] * 1;
						break;
						
					case "6":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[5]=c1.Check2();
						//option.nextLine();	
						totaltflist [5]= tflist[5] * 0.5;
						break;
						
					case "7":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[6]=c1.Check2();
						//option.nextLine();	
						totaltflist [6] = tflist[6] * 0.5;
						break;
						
					case "8":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[7]=c1.Check2();
						//option.nextLine();	
						totaltflist [7]= tflist[7]* 2;
						break;
						
					case "9":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[8]=c1.Check2();
						//option.nextLine();	
						totaltflist [8] = tflist[8] * 1;
						break;
						
					case "10":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[9]=c1.Check2();
						//option.nextLine();	
						totaltflist [9] = tflist[9] * 1;
						break;
					
					case "11":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[10]=c1.Check2();
						//option.nextLine();	
						totaltflist [10] = tflist[10] * 1;
						break;
						
					case "12":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[11]=c1.Check2();
						//option.nextLine();	
						totaltflist [11] = tflist[11]* 1;
						break;
						
					case "13":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						tflist[12]=c1.Check2();
						//option.nextLine();	
						totaltflist [12]= tflist[12] * 1;
						break;
						
					case "d":
						done = true;
						break;
					
							
					default :
						System.out.print("please try again"+"\n");
						break;
						
				}				
				
		
		}while (done == false);
		
		for (double i : totaltflist)
		    tf += i;
		
		
		
	}
	
	public double getTF() {
		return tf;
	}
	
	
}

```
# Experience Factors
```java
import java.util.Scanner;


public class ExperienceFactors implements Runnable {
	
	int [] eflist = {0,0,0,0,0,0,0,0};
	double [] totaleflist = {0,0,0,0,0,0,0,0};
	double ef;
	
	public ExperienceFactors() {
		this.eflist=eflist ;
		this.ef=ef;
	}
	@Override
	public void run() {
		Scanner option = new Scanner (System.in);
		boolean done = false;
		ErrorCheck2 c1= new ErrorCheck2();
		do {
		
				System.out.println("\n"+" Weighting Experience Factors  ");
				System.out.println("***************************************************************************"+"\n" );
				System.out.println("---------------------------------------------------------------------------");
				System.out.printf("|%4s|%50s |%10s |\n","No.","Factor Description                "," Project Rating");
				System.out.println("----------------------------------------------------------------------------");
				System.out.printf("|%-4s|%-50s |%-15d |\n","1.","Familiar with FPT software process",eflist[0]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","2.","Application experiance",eflist[1]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","3.","Paradigm expirience (OO)",eflist[2]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","4.","Lead analyst capability",eflist[3]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","5.","Motivation",eflist[4]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","6.","Stable Requirements",eflist[5]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","7.","Part-time workers",eflist[6]);
				System.out.printf("|%-4s|%-50s |%-15d |\n","8.","Difficulty of Programing language",eflist[7]);
				System.out.println("--------------------------------------------------------------------------");
				System.out.println("\n"+"***************************************************************************"+"\n" );
				System.out.println("1. Please enter numberof row you want to change the Project Rating"+"\n"+"2. rate each factor from 0 to 5. A rating of 0 means the factor is \n   irrelevant for this project, 5 means it is essential \n"+"3. insert \"d\" after you are done. ");
				System.out.print("\n>>");
				
				String ans = option.nextLine();
				
				switch (ans){
					case "1":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[0]=c1.Check2();
						//option.nextLine();
						totaleflist[0] = eflist[0]* 1; 
						break;
					
					case "2":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[1]=c1.Check2();
						//option.nextLine();
						totaleflist[1]  = eflist[1] * 0.5;
						break;
						
					case "3":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[2]=c1.Check2();
						//option.nextLine();
						totaleflist[2]  = eflist[2] * 1;
						break;
						
					case "4":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[3]=c1.Check2();
						//option.nextLine();
						totaleflist[3] = eflist[3] * 0.5;
						break;
						
					case "5":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[4]=c1.Check2();
						//option.nextLine();
						totaleflist[4]  = eflist[4] * 0;
						break;
						
					case "6":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[5]=c1.Check2();
						//option.nextLine();
						totaleflist[5]  = eflist[5]* 2;
						break;
						
					case "7":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[6]=c1.Check2();
						//option.nextLine();
						totaleflist[6] = eflist[6] * (-1);
						break;
						
					case "8":
						System.out.println("Please enter Project Rating.");
						System.out.print(">>");
						eflist[7]=c1.Check2();
						//option.nextLine();
						totaleflist[7] = eflist[7] * (-1);
						break;
						
					case "d":
						done = true;
						break;
						
							
					default :
						System.out.print("please try again"+"\n");
						break;
					
				}				
			
	
		}while (done == false);
		
		for (double i : totaleflist)
		    ef += i;
		
		
		
	}
		public double[] getEFlist() {
			
			return totaleflist;
			
		}
		public double getEF() {
			
			return ef;
		}
		
		
	
}

```
# Effort Rate
```java

public class ERCal implements Runnable{
	
	
	double er;
	double[] totaleflist;
	
	

	public ERCal (double [] totaleflist) {
		
		this.totaleflist = totaleflist;
	}

	@Override
	public void run() {
		
		
		if (totaleflist[0]<3) {
			er++;
		}
		if (totaleflist[1]<3) {
			er++;
		}
		if (totaleflist[2]<3) {
			er++;
		}
		if (totaleflist[3]<3) {
			er++;
		}
		if (totaleflist[4]<3) {
			er ++;
		}
		if (totaleflist[5]<3) {
			er ++;
		}
		if (totaleflist[6]>3) {
			er ++;
		}
		if (totaleflist[7]>3) {
			er ++;
		}
		
		if (er < 3)
			er = 20;
		
	    else if (er < 6)
			er = 28;
	    
	    else 
	    	er = 0;
		
	}
	
	public double getER() {
		return er;
	}

}

```
# Error handling 1
```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ErrorCheck {
	
	int ans;
	
	public ErrorCheck() {
		this.ans= ans;
	}
	
	public int Check1() {
		boolean a = true ;
		Scanner option = new Scanner (System.in);
		do {
			
			try {
				this.ans= option.nextInt();
				a = true ;
			}
			 catch (InputMismatchException exception)
		    {
		        System.out.println("Integers only, please try again.");
		        a = false;
		        option.nextLine();
		        System.out.print(">>");
		    }
		}while ( a == false );
		
		return this.ans;
	}
}

```
# Error handling 2
```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ErrorCheck2 {
	
	int ans;
	
	public ErrorCheck2() {
		this.ans= ans;
	}
	
	public int Check2() {
		boolean a = true ;
		Scanner option = new Scanner (System.in);
		do {
			
			try {
				do {
				this.ans= option.nextInt();
				a = true ;
				
				if(ans >5 ||ans<0) {
					 System.out.println(" rate each factor from 0 to 5, pls try again");
					 option.nextLine();
					 System.out.print(">>");
				}
				
				} while (ans >5 ||ans<0);
			}
			 catch (InputMismatchException exception)
		    {
		        System.out.println("Integers only, please try again.");
		        a = false;
		        option.nextLine();
		        System.out.print(">>");
		    }
		}while ( a == false );
		
		return this.ans;
	}
}

```
# output
![](https://github.com/TanShiJet/245210-STIW3054-A182-A1-Redo/blob/master/pic/Capture.PNG)
![](https://github.com/TanShiJet/245210-STIW3054-A182-A1-Redo/blob/master/pic/Capture1.PNG)
![](https://github.com/TanShiJet/245210-STIW3054-A182-A1-Redo/blob/master/pic/Capture2.PNG)
![](https://github.com/TanShiJet/245210-STIW3054-A182-A1-Redo/blob/master/pic/Capture3.PNG)
![](https://github.com/TanShiJet/245210-STIW3054-A182-A1-Redo/blob/master/pic/Capture4.PNG)
