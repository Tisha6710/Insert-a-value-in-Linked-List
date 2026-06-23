# Insert-a-value-in-Linked-List
package LinkedListttt;

public class Insertathead {
   static class Node{
       int data;
       Node next;
       Node(int data){
           this.data=data;
       }

   }

   static class ll{
       Node head=null;
       void insert(int val){
           Node temp=new Node(val);
           if(head==null){
               head=temp;
           }
           else{
               temp.next=head;
               head=temp;
           }
       }
       void display(){
           Node temp=head;
           while(temp!=null){
               System.out.println(temp.data+" ");
               temp=temp.next;
           }
       }


   }







    public static void main(String[] args) {
        ll l = new ll();

        l.insert(10); // 10
        l.insert(20); // 20 → 10
        l.insert(30); // 30 → 20 → 10
        l.insert(90);

        l.display();
    }

}

