# first-my-project-
 بدخشانی بدخشانی 
بسیار خوب. حالا ۵ پروژه عملی Network Programming را با زبان Java انجام می‌دهیم. کودها را در محیط NetBeans یا IntelliJ IDEA اجرا کنید.
تکلیف ۱۶: نمایش IP Address وب‌سایت
هدف: پیدا کردن IP یک وب‌سایت.
کود Java:
Write
Subject
Subject
import java.net.*;
public class FindIP { public static void main(String[] args) { try { InetAddress ip = InetAddress.getByName("google.com");
System.out.println("Website IP: " +
            ip.getHostAddress());

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
نتیجه: آدرس IP وب‌سایت Google نمایش داده می‌شود.
تکلیف ۱۷: نمایش نام کمپیوتر
Write
Subject
Subject
import java.net.*;
public class ComputerName { public static void main(String[] args) { try { InetAddress computer = InetAddress.getLocalHost();
System.out.println("Computer Name: " +
            computer.getHostName());

        System.out.println("IP Address: " +
            computer.getHostAddress());

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
نتیجه: نام کمپیوتر و IP آن نمایش داده می‌شود.
تکلیف ۱۸: ساخت Client و Server
ابتدا کود Server را اجرا کنید.
Server.java
Write
Subject
Subject
import java.net.*;
public class Server { public static void main(String[] args) { try { ServerSocket server = new ServerSocket(5000);
System.out.println("Server is running...");

        Socket socket = server.accept();

        System.out.println("Client Connected!");

        socket.close();
        server.close();

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
Client.java
Write
Subject
Subject
import java.net.*;
public class Client { public static void main(String[] args) { try { Socket socket = new Socket("localhost", 5000);
System.out.println("Connected to Server!");

        socket.close();

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
نتیجه: Client به Server وصل می‌شود.
تکلیف ۱۹: ارسال پیام از Client به Server
Server.java
Write
Subject
Subject
import java.net.; import java.io.;
public class Server { public static void main(String[] args) { try { ServerSocket server = new ServerSocket(5001);
System.out.println("Waiting for Client...");

        Socket socket = server.accept();

        BufferedReader input =
            new BufferedReader(
                new InputStreamReader(
                    socket.getInputStream()));

        String message = input.readLine();

        System.out.println("Client says: " + message);

        socket.close();
        server.close();

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
Client.java
Write
Subject
Subject
import java.net.; import java.io.;
public class Client { public static void main(String[] args) { try { Socket socket = new Socket("localhost", 5001);
PrintWriter output =
            new PrintWriter(
                socket.getOutputStream(), true);

        output.println("Hello Server!");

        System.out.println("Message Sent!");

        socket.close();

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
نتیجه: پیام Hello Server از Client به Server ارسال می‌شود.
تکلیف ۲۰: ساخت Chat ساده
Server.java
Write
Subject
Subject
import java.net.; import java.io.;
public class Server { public static void main(String[] args) { try { ServerSocket server = new ServerSocket(5002);
System.out.println("Chat Server Started...");

        Socket socket = server.accept();

        BufferedReader input =
            new BufferedReader(
                new InputStreamReader(
                    socket.getInputStream()));

        PrintWriter output =
            new PrintWriter(
                socket.getOutputStream(), true);

        String message = input.readLine();

        System.out.println("Client: " + message);

        output.println("Hello Client! Welcome.");

        socket.close();
        server.close();

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
Client.java
Write
Subject
Subject
import java.net.; import java.io.;
public class Client { public static void main(String[] args) { try { Socket socket = new Socket("localhost", 5002);
PrintWriter output =
            new PrintWriter(
                socket.getOutputStream(), true);

        BufferedReader input =
            new BufferedReader(
                new InputStreamReader(
                    socket.getInputStream()));

        output.println("Hello Server!");

        String response = input.readLine();

        System.out.println("Server: " + response);

        socket.close();

    } catch (Exception e) {
        System.out.println(e);
    }
}
}
طریقه اجرای پروژه‌ها
۱. برنامه NetBeans را باز کنید.
۲. یک Java Project جدید بسازید.
۳. برای هر تکلیف یک Class جداگانه بسازید.
۴. کود را داخل Class مربوطه بنویسید.
۵. ابتدا Server را اجرا کنید.
۶. بعد Client را اجرا کنید.
۷. نتیجه را در Output مشاهده کنید.
نکته مهم: در تکلیف ۱۸ تا ۲۰، Server و Client باید جداگانه اجرا شوند.
پیشنهاد می‌کنم ابتدا تکلیف ۱۶ را در کمپیوتر اجرا کنیم و بعد به ترتیب پیش برویم.