# Install nuget package
All you need is to install the following package Microsoft.AspNetCore.Authentication.Google

# Obtain the Google Keys for OAuth
Here are some basic instructions on how to do that
https://learn.microsoft.com/en-us/aspnet/core/security/authentication/social/google-logins?view=aspnetcore-8.0

# Configure your application
There is multiple ways but one way is to create an extension method to include all of the items required for the authentication.

```csharp 
public static IServiceCollection AddGoogleAuth(this IServiceCollection s)
{
    s.AddAuthentication("Cookies")

        .AddCookie(opt =>
        {
            // This will be the name of the cookie and the path the authentication flow
            // will use to create the challange
            opt.Cookie.Name = "GoogleOauth";
            opt.LoginPath = "/auth/google-login";

        }).AddGoogle(opt =>
        {
            //Google credentials for OAuth
            opt.ClientId = ConfigManager.Get("GoogleAuthId"); //Using custom configuration class
            opt.ClientSecret = ConfigManager.Get("GoogleAuthSecret");

            //Maps the information coming from Google into the correct claims
            opt.ClaimActions.MapJsonKey("urn:google:profile", "link");
            opt.ClaimActions.MapJsonKey("urn:google:image", "picture");

            //This is the route that will redirected to after the challenge, you need to make sure
            //it is also configured in the Google console under the API Credentials
            //https://console.cloud.google.com/apis/credentials
            //For the Linux environment there is an issue around the path not using https by default
            //and using http that causes the path not to match because Google always expect https, in this
            //guide there is more information on how to solve the issue, but here is a reference to the problem
            //https://github.com/googleapis/google-api-dotnet-client/issues/1899#issue-951145621
            opt.CallbackPath = "/signin-google"; 

            //Event that is triggered after the use is authenticated
            opt.Events.OnCreatingTicket = context =>
            {
                //Here you can add your own code to create other claims or other type of validations
                context?.Identity?.AddClaim(new Claim("providerName", "Google"));
                //This method is checking for user email and just adding a role, something like this example
                // ``identity.AddClaim(new Claim(ClaimTypes.Role, "Admin"));``
                CheckForAdmin(context?.Identity);
                return Task.CompletedTask;
            };
        });
    return s;
}
```

## Dealing with Linux Issue with https
As described in the block above there my be an instance in which in the Linux environment there is a problem with the Google Callback Path you may get an error like this
![Redirect Error Message](https://user-images.githubusercontent.com/7973587/126723401-bea9f870-1759-4538-818c-6f4104c96c71.png)

There is a guide on how to solve the problem here


https://github.com/googleapis/google-api-dotnet-client/issues/1899


At any rate you can also add the following code to solve the problem in a two-part approach.

### Configure Forwarded Headers Options

```csharp
public static IServiceCollection AddForwardedHeadersConfiguration(this IServiceCollection s)
{
    s.Configure<ForwardedHeadersOptions>(options => {
        options.ForwardedHeaders =
            ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;

        // Only loopback proxies are allowed by default. Clear that restriction because forwarders are
        // being enabled by explicit configuration.
        options.KnownNetworks.Clear();
        options.KnownProxies.Clear();
    });
    return s;
}
```

### Apply Configuration
In the Program.cs make sure to add the following line of code after the app is build

```csharp
// Make sure to  add the code before the app is built
var app = builder.Build();

// Required to solve the issue too
app.UseHttpsRedirection();

// This is the method required to fix the problem
app.UseForwardedHeaders();
```

# Configure the Controllers
As stated also in the above OAuth will required an endpoint or controller to provide the challange, here is a very basic implementation of what is needed for the controllers

```csharp
[Route("/[controller]")]
[ApiController]
public class AuthController : ControllerBase
{
    [AllowAnonymous]
    [HttpGet("google-login")] //This mathches the configuration of the Google Auth
    public IActionResult GoogleLogin()
    {

        // Adds the properties ad redirect information
        // this could be change to include a redirect as part
        // of a query string if required
        var prop = new AuthenticationProperties()
        {
            RedirectUri = "/"
        };

        // Creates tthe challange
        var challange = Challenge(prop, GoogleDefaults.AuthenticationScheme);

        return challange;
    }

    [AllowAnonymous]
    [HttpGet("logout")]
    public async Task<IActionResult> Logout()
    {
        // Signout the user from the OAuth flow
        await HttpContext.SignOutAsync();

        // Redirect to root so that when logging back in, it takes to home page
        return Redirect("/");
    }
}
```

