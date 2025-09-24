package fag;

import java.util.Scanner;

public class Aula26 {
	public static void main(String[] args) {
	       
	       Scanner scanner = new Scanner(System.in);
	       int op=0,senha=0,senhaCerta=123,tentativa=0;
	       float saldo=0, historico=0;
	       boolean acess=false;
	       
	       while(tentativa<3) {
		       System.out.println("Digite a senha...");
		       senha = scanner.nextInt();
		       if(senha==senhaCerta) {
		    	   System.out.println("Seja bem vindo!");  
		    	   acess=true;
		    	   tentativa=4;
		       } else {
			    	   tentativa++;
			    	   System.out.println("---------------------------");
			    	   System.out.println("Senha incorreta....");
			    	   System.out.println("Tentativa:"+tentativa+" Limite de 3 tentativas...");
			    	   System.out.println("---------------------------");
			   
		     }

		       if(acess==true) {
		    	   
			       while(op!=4) {
			    	   System.out.println("---------------------------");
				       System.out.println("1-Consultar saldo");
				       System.out.println("2-Depositar dinheiro");
				       System.out.println("3-Sacar dinheiro");
				       System.out.println("4-Sair");
				       op = scanner.nextInt();
			    	   System.out.println("---------------------------");
		
			       
				       if(op==1) {
				    	   System.out.println("Vc optou por consultar");
				    	   System.out.println("Saldo atual: R$" + String.format("%.2f",saldo));
				       
				       }else if(op==2) {
				    	   System.out.println("Vc optou por depositar");
				    	   System.out.println("Insira o valor a ser depositado....");
				    	   float dep = scanner.nextFloat();
				    	   if(dep>0) {
					    	   saldo = saldo + dep;
					    	   System.out.println("Vc depositou "+String.format("%.2f",dep)+" reais");
					 	   }else{
				    		   System.out.println("Deposite um valor maior que zero...");
				    	   }
			
				       }else if(op==3) {
				    	   System.out.println("Vc optou por sacar");
				    	   System.out.println("Insira o valor a ser sacado....");
				    	   float saq = scanner.nextFloat();
			    		   historico=historico+ saq;
				    	   if(historico<=500) {
					    	   if(saq<=saldo) {
					    		   System.out.println("Vc sacou "+String.format("%.2f",saq)+" reais");
					    		   saldo=saldo-saq;
					    		   saq=0;
					    	   }else {
						    	   System.out.println("Saldo insuficiente...");
					    	   }
				    	   }else {
				    		   System.out.println("Voce exedeu o limite diario de sacar 500 reais");
		
				    	   }
				        	}else if(op==4){
				        		System.out.println("Vc optou por sair");
				        	}else {
				        		System.out.println("Opcao invalida\n Insira uma opcao valida");
				        		System.out.println("---------------------------");
				        	}
			       		} 
		       }
	       }      
	}
}
