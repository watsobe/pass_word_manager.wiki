## [PASS-040] - Basic Wireframe App

LOE: 3 hr

As a SW designer,
create a basic visual guide that represents the skeletal framework of the app 
So that I can understand the layout

AC:  
* Create clean app that is simple to understand and use  

****************************
*REVISED* - Flask issue
****************************
<!DOCTYPE HTML>

<HTML>
    <HEAD>
        <H2>Personal Password Manager</H2>
    </HEAD>
    <BODY>
        <H3>Password and Accounts Management</H3>
        <IMG SRC="https://user-images.githubusercontent.com/25227237/86294322-4db55380-bbc2-11ea-9ee4-f11212970d77.jpg"><BR>
        <H2>Accounts Management Page!</H2>
        <TABLE border="1" width="70%">
          <TR>
            <TD><B>First Name:</B></TD>
            <TD>{{obj.fname}}</TD>
          </TR>
          <TR>
            <TD><B>Last Name:</B></TD>
            <TD>{{obj.lname}}</TD>
          </TR>
          <TR>
            <TD><B>Web Site:</B></TD>
            <TD>{{obj.url}}</TD>
          </TR>          
          <TR>
            <TD><B>Password:</B></TD>
            <TD>{{obj.pwd}}</TD>
          </TR>
        </TABLE>
    </BODY>
</HTML>