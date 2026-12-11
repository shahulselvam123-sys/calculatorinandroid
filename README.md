# Ex.No:5 Develop a simple calculator using android studio.

## AIM:

To develop a program to develop a simple calculator in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Artic Fox)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as calculator and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout using UI components in activity_main.xml.

Step 6: Display the calculator operation in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the text “calculator operation”.
Developed by: Ragul s
Registeration Number : 212225230222
*/
```

#### MainActivity.java
```

package com.example.calculator;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText etInput;
    String display = "";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etInput = findViewById(R.id.etInput);

        int[] ids = {
            R.id.btn0, R.id.btn1, R.id.btn2, R.id.btn3,
            R.id.btn4, R.id.btn5, R.id.btn6, R.id.btn7,
            R.id.btn8, R.id.btn9, R.id.btnAdd, R.id.btnSub,
            R.id.btnMul, R.id.btnDiv
        };

        for (int id : ids) {
            Button b = findViewById(id);

            b.setOnClickListener(v -> {
                display += b.getText().toString();
                etInput.setText(display);
            });
        }

        // Clear Button
        findViewById(R.id.btnC).setOnClickListener(v -> {
            display = "";
            etInput.setText("");
        });

        // Equal Button
        findViewById(R.id.btnEq).setOnClickListener(v -> {
            try {
                String[] p;

                if (display.contains("+")) {
                    p = display.split("\\+");
                    display = String.valueOf(
                        Double.parseDouble(p[0]) +
                        Double.parseDouble(p[1]));
                }
                else if (display.contains("-")) {
                    p = display.split("-");
                    display = String.valueOf(
                        Double.parseDouble(p[0]) -
                        Double.parseDouble(p[1]));
                }
                else if (display.contains("*")) {
                    p = display.split("\\*");
                    display = String.valueOf(
                        Double.parseDouble(p[0]) *
                        Double.parseDouble(p[1]));
                }
                else if (display.contains("/")) {
                    p = display.split("/");
                    display = String.valueOf(
                        Double.parseDouble(p[0]) /
                        Double.parseDouble(p[1]));
                }

                etInput.setText(display);
            }
            catch (Exception e) {
                etInput.setText("Error");
                display = "";
            }
        });
    }
}
```

#### activity_main.xml
```

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="10dp">

    <EditText
        android:id="@+id/etInput"
        android:layout_width="match_parent"
        android:layout_height="60dp"
        android:hint="0"
        android:textSize="25sp"
        android:enabled="false"/>

    <!-- First Row -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <Button android:id="@+id/btn7"
            android:text="7" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btn8"
            android:text="8" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btn9"
            android:text="9" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btnDiv"
            android:text="/" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>
    </LinearLayout>

    <!-- Second Row -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <Button android:id="@+id/btn4"
            android:text="4" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btn5"
            android:text="5" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btn6"
            android:text="6" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btnMul"
            android:text="*" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>
    </LinearLayout>

    <!-- Third Row -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <Button android:id="@+id/btn1"
            android:text="1" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btn2"
            android:text="2" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btn3"
            android:text="3" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btnSub"
            android:text="-" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>
    </LinearLayout>

    <!-- Fourth Row -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <Button android:id="@+id/btn0"
            android:text="0" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btnC"
            android:text="C" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btnEq"
            android:text="=" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>

        <Button android:id="@+id/btnAdd"
            android:text="+" android:layout_weight="1"
            android:layout_width="0dp" android:layout_height="60dp"/>
    </LinearLayout>

</LinearLayout>
```

## OUTPUT

<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/5ce6f949-9d40-4f25-948e-9656d4e06e39" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/b5fcc289-f888-4aa4-8b9a-0f3da2a91592" />



## RESULT
Thus a Simple Android Application develop a program to create simple calculator in Android Studio is developed and executed successfully.
