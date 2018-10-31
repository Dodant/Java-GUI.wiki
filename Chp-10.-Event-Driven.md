
```Java

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*; //event클래스를 import한다.

public class Layout extends JFrame {
    public Layout(){
        Container cp = getContentPane();
        setLayout(new FlowLayout());
  
        JButton btn = new JButton("Action!!");
        btn.addActionListener(new _MyActionListener()_);
        add(btn);
        setTitle("Hello");
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setVisible(true);
        setSize(300,300);
    }
    public static void main(String[] args) {
        new Layout();
    }
}

class MyActionListener implements ActionListener{ //인터페이스를 불러온다
    public void actionPerformed(ActionEvent e){
       JButton b = (JButton)e.getSource();
       if(b.getText().equals("Action"))
           b.setText("액션");
       else
           b.setText("Action");
    }
}
```

### 별도로 외부에 클래스을 만들어주는 편이다. 


### 콘솔에 띄워줄 수도 있다.

```java
class MyActionListener implements ActionListener{
    public void actionPerformed(ActionEvent e){
        JButton b = (JButton)e.getSource();
        if(b.getText().equals("A"))
            System.out.println("a");
        else if(b.getText().equals("B"))
            System.out.println("b");
        else
            System.out.println("c");
    }
}
```