## How to Insert Data into an Oracle Database from an ASP.NET Web Application

This tutorial explains how to insert data into an Oracle database from your ASP.NET web application without the hassle of fixing connection issues or debugging errors. 

Here are the four simple steps to do this:
* Step 1: Creating an ASP.NET Application in Visual Studio
* Step 2: Adding the Oracle NuGet Package to the Project
* Step 3: Create a Form with Input Fields
* Step 4: Connect to the Oracle Database and Insert Data

### Prerequisite
To complete this tutorial, you need the basic knowledge of the following:
* Visual Studio.
* CS.
* HTML.
* CSS.
* Oracle Database.
* Oracle SQL Developer.

Now, let’s get into the tutorial.

### Step 1: Creating an ASP.NET Application in Visual Studio
1. Open Visual Studio and click Create a new project.
1. In the search box, type ASP.NET and select ASP.NET Web Application (.NET Framework) from the options.
1. Click Next to continue.



1. Enter a Project name (e.g., LoginApp) and select a Location to save it.
1. Click Create to continue.

Note: Do not change your .NET Framework version from the default 4.7.2, except if you are on a different version.












1. Select Empty as the project template and click Create.

1. Wait for the action to complete, and you will be redirected to your ASP.NET web application page.

The next step is to add an Oracle NuGet package to your project.

Step 2: Adding the Oracle NuGet Package to the Project
Oracle NuGet Package allows you to interact easily with an Oracle database from your ASP.NET application. The NuGet package used in this tutorial is [Devart.Data.Oracle NuGet](https://www.nuget.org/packages/devart.data.oracle/). Follow the steps below to add it to your project:
Navigate to the title bar and click Project > Manage NuGet Packages.

Click Browse and search for Devart.Data.Oracle.
Select the package and click Install.

Accept any dependencies to complete the installation.
Note: When installation is complete, it’ll display Finished in the output.











Step 3: Create a Form with Input Fields

You can create any form of your choice with HTML and CSS or use the simple login form created for this tutorial. Follow the steps below to create it:

Right-click on your application in the Solution Explorer.



Select Add > Web Form.





Name your form (e.g., LoginForm) and click Ok.



When your form loads, write the following HTML table code inside the body tag:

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



To complete the empty <td></td> in Username and Password, use the ASP.NET Textbox. The last <td></td> is the Login button. Use the ASP.NET button option to complete it. Follow the steps below to do this:
On your side panel, click Toolbox if it is open. If not, select View > Toolbox.



When the Toolbox opens, find Textbox in the options, drag and drop this between the empty <td></td> for Username and Password.




Result:



Find Button in the Toolbox options. Drag and drop it into the last HTML <td></td>. Change the Text = “Button” to Text = “Login.”


Add TextMode="Password" to the password textbox. This will change the password from text to dots when filling out the form.












Open Design to see your form.



Add CSS style to the form to improve the appearance. To complete this:
Give your HTML form a heading to style it separately (optional).
Add a CSS class to the Login button to style it separately.


Copy this CSS style into the head tag of your HTML code.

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


Make the form interactive with some C# and JavaScript code. 
To load the aspx.cs code page, open Design, right-click the Login button, and select View Code.



Navigate to the Toolbar icon at the top right corner of the page and click the Standard Toolbar options icon > Properties Window.

Return to the HTML form code and switch to Design .
Select the Username textbox.
Scroll through the Property tools to find the textbox ID and change it.

Repeat this process to change the password ID.
Open the aspx.cs code page and add the following code:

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





Execute the entire code to view the form on Chrome or your desired web browser.

Here is the form, and everything works fine. 

Step 4: Connect to the Oracle Database and Insert Data
There are two actions required to complete this step. 
Set up the Oracle database connection
Execute the insert


Step up the Oracle database connection.

On your Oracle SQL Developer, create a new database connection and add a schema.
On the schema, create the [table](https://www.devart.com/dotconnect/oracle/articles/tutorial-create-objects.html) you want to use to insert data from the ASP.NET web application.
Return to Visual Studio to complete this action.
On Visual Studio, navigate to Solution Explorer at the right side panel of your page, click your application name, and double-click on Web Config. This will open the configuration page.


If Solution Explorer is not opened already on the right panel of your page, click View>Solution Explorer.


Add the following connection string inside <configuration>:
<connectionStrings>
  <add name="OracleDbContext"
       connectionString="User Id=your_username;Password=your_password;Server=your_server;Service Name=your_servicename;Direct=True;"providerName="Devart.Data.Oracle" />
</connectionStrings>



Replace your_username, your_password, your_server, and your_servicename with the Oracle database credentials you used while creating the connection on SQL Developer. 

Note: You can use your SID instead of your service name.

The Direct=True; parameter is among the many benefits of Devart.Data.Oracle. It enables direct connectivity to Oracle databases without Oracle Client software. 

Learn more about Devart.Data.Oracle here.

After you have set the connection, the last step is to execute the insert query.
Execute the insert query.
Follow the steps below to do this:
Modify the CS code in aspx.cs file to use Devart.Data.Oracle and execute an insert query to insert login details in your oracle database.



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


Run the code and try out the form as many times as you can to ensure everything is working perfectly.



Go to your Oracle database to see if the data from the ASP.NET web application has been inserted. 

Run SELECT * FROM APP_USER.USERS;


Everything works fine. The username and password data from the form are inserted into the database.

Note: APP_USER is the name of the SQL schema created for this tutorial, while USERS is the name of the table.

You just learned how to insert data into your Oracle database from your ASP.NET web application. 

Happy Coding. 
References
[How to Create Oracle Table Using dotConnect for Oracle](https://www.devart.com/dotconnect/oracle/articles/tutorial-create-objects.html)
[How to Connect to Oracle in .NET with C#](https://www.devart.com/dotconnect/oracle/connect-to-oracle-database.html)
[C# Devart.Data.Oracle (How It Works For Developers)](https://ironpdf.com/blog/net-help/csharp-devart-data-oracle/)
[ASP.NET Web Pages - Tutorial](https://www.w3schools.com/asp/webpages_intro.asp)
[SQL Tutorial](https://www.w3schools.com/sql/default.asp)
[Google Developer Documentation Style Guide](https://developers.google.com/style)