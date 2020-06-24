#  Set of user stories to achieve MVP1

# Outcome
_An MVP solution that will allow users to securely store sensitive credentials that include UIDs, passwords, keys, and associated resources._

# User Stories

## [PASS-011] - Create basic web app

LOE: 1 hr

As a web developer,
I want to build the basic client-side MVC web app,
So that I can implement the UI/UX for the PASS app

AC:
* Run the web app and see a basic web page into which to build the PASS app
* ...

## [PASS-012] - Wireframe out the basic web app
*Build HTML Structure

LOE: 1.5 hr

As a web developer,
build basic web app wireframe.

AC:
* Capture major components of Web page


<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
   "http://www.w3.org/TR/html4/strict.dtd">
<HTML>
    <HEAD>
        <TITLE>Securing Your Accounts</TITLE>
    </HEAD>
    <BODY>
        <H1>Password and Accounts Management</H1>
        <IMG SRC=..\image.jpg><BR>
        <P>Accounts Management Page!!</P>
        <TABLE border="1" width="70%">
          <TR>
            <TD><B>Name:</B></TD>
            <TD>{{obj.name}}</TD>
          </TR>
          <TR>
            <TD><B>City:</B></TD>
            <TD>{{obj.city}}</TD>
          </TR>
          <TR>
            <TD><B>State:</B></TD>
            <TD>{{obj.state}}</TD>
          </TR>          
          <TR>
            <TD><B>Rank:</B></TD>
            <TD>{{obj.rank}}</TD>
          </TR>
        </TABLE>
    </BODY>
</HTML>
## [PASS-013] Architectural Diagram - Develop Flow Diagrams

LOE: 2 hr

As an Engineer,
I want to build the basic flow diagram,
So that I can provide the best UX

AC:
* verify all decision points ingress and egress
* ...

## Input Form

**User Story Title**: Input fields and table used to capture user credentials
**Priority**: [TBD1]
**Level of Effort (LOE) Estimate: [TBD1_LOE]**

**As a** Software Engineer,
**I want to** build and input form that captures user input into a table,
**So  that I ** can capture the users credentials to convert into secure hashes.

**Acceptance Criteria (AC), or Exit Criteria (EC)**
**Given** quick setup of input data and data store table,
**When** built,
**Then** table can be sent to hashing function for securing users credentials.