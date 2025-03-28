
One of the easiest ways to manage data and enhance performance is to integrate your ASP.NET web application with an Oracle Database. This allows you to easily insert data into your Oracle Database from the ASP.NET web application you created. However, you can spend more time fixing connection issues or debugging errors if this is not done properly. 

This tutorial provides a step-by-step explanation of how to insert data into an Oracle Database from your ASP.NET web application. 

Below are the four simple steps you need to do this:
Creating an ASP.NET application in Visual Studio.
Adding the Oracle NuGet package to the application.
Creating a form with input fields for data entry.
Connecting to the Oracle database and inserting data into a table.
Prerequisite
To complete the tutorial, you should have a basic knowledge of Visual Studio, C#, HTML, CSS, Oracle Database, and Oracle SQL Developer.
Now, let’s get into the tutorial.
Step 1: Creating an ASP.NET Application in Visual Studio
Open Visual Studio and select Create a new project.

In the search box, type ASP.NET and select ASP.NET Web Application (.NET Framework) from the options.
Click Next to continue.

Enter a project name (e.g., LoginApp) and select a location to save it.
Click Create to continue.

Note: Do not change your .NET Framework version from the default 4.7.2, except if you are on a different version.
Select Empty as the project template and click Create.


6. Wait for the action to complete, and you will be redirected to your ASP.NET web application page.

The next step is to add an Oracle NuGet package to your project.

Step 2: Adding the Oracle NuGet Package to the Project
Oracle NuGet Package allows you to interact easily with an Oracle database from your ASP.NET application. The NuGet package used in this tutorial is Devart.Data.Oracle NuGet package. Follow the steps below to add it to your project:
Navigate to the title bar and click Project > Manage NuGet packages

3. On the Nuget Package page, click Browse and search for Devart.Data.Oracl.
4. Select the package, and click Install.

5. Accept any dependencies to complete the installation.
Note: When installation is complete, it’ll display finished in the output.


Step 3: Create a Form with Input Fields

You can create any form of your choice with HTML and CSS or use the simple login form created for this tutorial. Follow the steps below to create it:

1. Right-click on your application in solution explorer


2. Select Add > Web Form



3. Enter the name of your form and click Ok


4. When the form page loads, write the following HTML table code in the body tag:
 
 ```html
<table align="center">
  <tr>
    <td>Username</td>
    <td></td>
  </tr>
   
  <tr>
    <td>Password</td>
    <td></td>
  </tr>

  <tr>
    <td></td>
    <td></td>
  </tr>
</table>
``` 


5. To complete the empty table data element <td></td> created for Username and Password, use the ASP.NET Textbox. The last table data with no text is the Login button. Use the ASP.NET button option to complete it. Follow the steps below to do this:

On your side panel, click Toolbox if it is open. If not, navigate to View > Toolbox.


When the Toolbox opens, find Textbox in the options, drag and drop this in the empty html table data <td></td> for Username and Password.




Result:



Find Button in the Toolbox options. Drag and drop it into the last table data element. Change the Text = “Button” to Text = “Login.”

Add TextMode="Password" to the password textbox. This will change the password from text to dots when filling out the form.



Open Design to see your form


Add CSS style to the form to improve the appearance. To complete this:

Add a heading to your HTML form and a CSS class to the Login button to style them separately.


Copy this CSS style into the head section of your HTML code.

 ```CSS
<style>
     body {
         font-family: Arial, sans-serif;
         background-color: #f4f4f4;
         margin: 0;
         padding: 0;
     }
     h1 {
         text-align: center;
         color: #333;
     }
     form {
         width: 300px;
         background: white;
         padding: 20px;
         margin: 50px auto;
         border-radius: 8px;
         box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
     }
     table {
         width: 100%;
     }
     td {
         padding: 10px;
     }
     input[type="text"], input[type="password"] {
         width: 100%;
         padding: 8px;
         border: 1px solid #ccc;
         border-radius: 5px;
         outline: none;
     }
     input[type="text"]:focus, input[type="password"]:focus {
         border-color: #007BFF;
     }
     .btn-login {
         width: 100%;
         padding: 10px;
         background-color: #007BFF;
         color: white;
         border: none;
         border-radius: 5px;
         cursor: pointer;
         font-size: 16px;
     }
     .btn-login:hover {
         background-color: #0056b3;
     }
 </style>
``` 


The next step is to make the form interactive with some C# and JavaScript code. 

Open design, right-click the Login button, and select View Code to load the code page



Navigate to the Toolbar icon at the top right corner of the page and click Standard Toolbar options > Properties Window

Return to the HTML code page and switch to Design 
Select the Username box
Scroll through property tools to find the textbox ID and change it.

Repeat this process to change the password ID.

Open the aspx.cs code page and add the following code:

 ```cs
String username = txtUser.Text;
 String password = txtPass.Text;
 if (!string.IsNullOrEmpty(username) && !string.IsNullOrEmpty(password))
 {
     Response.Write("<script type='text/javascript'>alert('Login Successful')</script>");
 }
 else
 {
     Response.Write("<script type='text/javascript'>alert('Login Error: Username and Password cannot be empty')</script>");

 }
``` 



Execute the entire code to view and fill the form on Chrome or your desired web browser.

Here is the form and everything works fine. 

Step 4: Connect to the Oracle Database and Insert Data
There are two actions required to complete this step. 
Set up the Oracle database connection
Execute the insert

Step up the Oracle database connection
On your Oracle SQL Developer, create a new database connection and add a schema.
On the schema, create the table you want to use to insert data from ASP.NET web application.
Return to Visual Studio to complete this action.
On visual studio, navigate to Solution Explorer at the right side panel of your page, click on your Application, and double-click on Web Config. This will open the configuration page.

If Solution Explorer is not opened already at the right panel of your page, click View>Solution Explorer


Add the following connection string inside <configuration>:

```xml
<connectionStrings>
  <add name="OracleDbContext"
       connectionString="User Id=your_username;Password=your_password;Server=your_server;Service Name=your_servicename;Direct=True;"providerName="Devart.Data.Oracle" />
</connectionStrings>
``` 


Replace your_username, your_password, your_server, and your_servicename with the Oracle database credentials you used while creating the connection on SQL. 

Note: You can use your SID instead of your service name.

The Direct=True; parameter is among the many benefits of Devart.Data.Oracle. It enables direct connectivity to Oracle databases without Oracle Client software.

After you have set the connection, the last step is to execute the insert query.
Execute the insert query
To do this, modify the CS code in the aspx.cs file to use Devart.Data.Oracle and execute an 
insert query to insert login details in your oracle database.

```cs
using System;
using System.Web.UI;
using Devart.Data.Oracle;
using System.Configuration;

namespace LoginApp
{
    public partial class LoginForm : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (!IsPostBack)
            {
                txtUser.Text = "";
                txtPass.Text = "";
            }
        }

        protected void btnLogin_Click(object sender, EventArgs e)
        {
            string username = txtUser.Text.Trim();
            string password = txtPass.Text.Trim();

            if (string.IsNullOrEmpty(username) || string.IsNullOrEmpty(password))
            {
                Response.Write("<script>alert('Error: Username and Password cannot be empty');</script>");
                return;
            }

            if (InsertUser(username, password))
            {
                Response.Write("<script>alert('Login Successful.');</script>");
            }
            else
            {
                Response.Write("<script>alert('Error');</script>");
            }
        }

        private bool InsertUser(string username, string password)
        {
            string connString = ConfigurationManager.ConnectionStrings["OracleDbContext"].ConnectionString;

            using (OracleConnection conn = new OracleConnection(connString))
            {
                try
                {
                    conn.Open();
                    string sql = "INSERT INTO USERS (USERNAME, PASSWORD) VALUES (:username, :password)";

                    using (OracleCommand cmd = new OracleCommand(sql, conn))
                    {
                        cmd.Parameters.Add("username", OracleDbType.VarChar).Value = username;
                        cmd.Parameters.Add("password", OracleDbType.VarChar).Value = password;

                        int rowsAffected = cmd.ExecuteNonQuery();
                        return rowsAffected > 0;
                    }
                }
                catch (OracleException ex)
                {
                    Response.Write("<script>alert('Database Error: " + ex.Message + "');</script>");
                    return false;
                }
                catch (Exception ex)
                {
                    Response.Write("<script>alert('Error: " + ex.Message + "');</script>");
                    return false;
                }
            }
        }
    }
}
``` 

Run the code and try out the form as many times as you can to ensure everything is working perfectly.



Go to your Oracle database to see if the data from the ASP.NET web application has been inserted. 

Run SELECT * FROM APP_USER.USERS;


Everything works fine. The username and password data from the form are inserted into the database.

Note: APP_USER is the name of the SQL schema created for this tutorial, while USERS is the name of the table.

You just learned how to insert data into your Oracle database from your ASP.NET web application. 

Happy Coding




