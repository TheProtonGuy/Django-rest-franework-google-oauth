# Django Rest Framework Google Oauth

This document & tutorial guides you through setting up google login/signup in your django project using google sdk and jwt 

## The backend 
### 1. The flow
![flow](drfoauth.png){ width=700px }

### 2. Setting up a Django Project

- Create and enter the desired directory for project setup.

- Create a virtual environment using pipenv or other means:

    ```shell
    pip install pipenv
    pipenv shell
    ```

- pipenv de-activation and re-activation

- Install Django & Django rest framework

    ```shell
    pip install django djangorestframework
    ```

- Create a Django project called AuthenticationProject:

    ```shell
    django-admin startproject AuthenticationProject
    ```

- Create an app called Core:

    ```shell
    python manage.py startapp Core
    ```

- Open the project in your code editor.

- Add the app ```Core``` and ```rest_framework``` to project's ```INSTALLED_APPS``` settings.

- Create URLs for the app and register them in the project's URLs.

- Return "Hello World" from a view to test setup:
    - Create view
        ```python
        from rest_framework.response import Response
        from reest_framework.decorators import api_view

        @api_view(['GET'])
        def Home(request):

            return Response("Hello world")
        ```
    - Map view to url:

        ```python
        path('', views.Home),
        ```
- Setting up environment variables:
    - install decouple:
        ```bash
        pip install python-decouple
        ```
    - Create .env file and add DEBUG & ALLOWED_HOSTS:
        ```env
        DEBUG=TRUE
        ALLOWED_HOSTS=*,
        ```
    - Import decouple and make use of env variables:
        ```python
        from decouple import config

        DEBUG = config('DEBUG', cast=bool)

        ALLOWED_HOSTS = config('ALLOWED_HOSTS').split(',')
        ```

### 3. Create User model:

- In core, head to `models.py` and add the following:
```python
REGISTRATION_CHOICES = [
    ('email', 'Email'),
    ('google', 'Google')
]

class CustomUserManager(BaseUserManager):
    def create_user(self, email, password=None, **extra_fields):
        if not email:
            raise ValueError('The Email field must be set')
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user

    def create_superuser(self, email, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)

        if extra_fields.get('is_staff') is not True:
            raise ValueError('Superuser must have is_staff=True.')
        if extra_fields.get('is_superuser') is not True:
            raise ValueError('Superuser must have is_superuser=True.')

        return self.create_user(email, password, **extra_fields)

class User(AbstractBaseUser, PermissionsMixin):
    email = models.EmailField(unique=True, help_text="The user's unique email address.")
    first_name = models.CharField(max_length=30, default='', null=True, blank=True, help_text="The user's first name.")
    last_name = models.CharField(max_length=30, default='', null=True, blank=True, help_text="The user's last name.")

    registration_method = models.CharField(max_length=20, choices=REGISTRATION_CHOICES, default='email')

    is_staff =  models.BooleanField(default=False)
    is_superuser = models.BooleanField(default=False, help_text="Indicates whether the user has all admin permissions. Defaults to False.")
    is_active = models.BooleanField(default=False, help_text="Indicates whether the user account is active. Defaults to False and user needs to verify email on signup before it can be set to True.")
    date_joined = models.DateTimeField(auto_now_add=True, help_text="The date and time when the user joined.")
    
    def __str__(self):
        return self.email

    objects = CustomUserManager()

    USERNAME_FIELD = 'email'

    def get_full_name(self):
        return f"{self.first_name} {self.last_name}"
```

- Set the user model in `settings.py` file:
```python
AUTH_USER_MODEL = 'Core.CustomUser'
```

- Make migrations and migrate:
```bash
python manage.py makemigrations
python manage.py migrate
```

- Create a superuser
    ```shell
    python manage.py createsuperuser
    ```

### 3. Install Simplejwt & Configure Token Endpoints

- We will be following the documentation to setup Simple JWT here: https://django-rest-framework-simplejwt.readthedocs.io/en/latest/getting_started.html

- Test endpoints to see if you can login and refresh tokens

- For more explanation on JWT auth, click the video below:
    - [![JWT Authentication](https://img.youtube.com/vi/RZ5UO7chzfs/0.jpg)](https://www.youtube.com/watch?v=RZ5UO7chzfs)

### 4. Create a new project on google
- Head to google cloud consle below:
    ```https://console.cloud.google.com/```

- Click on the project tab and select 'New Project'

- Give your project a name and click create

- Wait for project to get created

### 5. Setup OAUTH Consent Screen

This is where we setup what a user sees when they click 'Signin with google'. We need to set this up before we can get OAuth credentials

- Select project after it has been created

- Expand navigation menu on the left and select:
    - APIs & Services > OAuth Consent Screen

- Under overview, go through with the process

- Under branding, 
    - Fill in app name & select user support email
    - Upload a logo (optional)
    - optionally add app domains 
    - We will leave authorized domains for now
    - Fill in a developer contact info
    - click save and continue

- Next we need to add scopes for the information we want to get access to from the google account:
    - Click data access
    - Click Add or remove scopes
    - Select the first 2 options (These will give us access to information lile a user's email, name, profile photo, ....)
    - Click update
    - Click save and continue

- Summary
    - Make sure all the info are correct
    - Back to dashboard


### 4. Create Credentials
We are going to make use of these credentials in our django project 

- Click credentials in the side nav

- Click:
    ```Create credentials > OAuth client Id```

- Appication type should be web application

- Give it a name

- Next, we ned to fill authorised javascript origins:
    - Add url where website is hosted/running:
        ```
        http://127.0.0.1:5500
        http://localhost:5500
        ```

        make sure you add exactly those urls

    - Click create
    - Download created credentials
- Next, we need to add Authorized redirect URIs:
    - Add url where website is hosted/running:
        ```
        http://127.0.0.1:5500
        ```

- Download the client id and client secret

### 5. Setting up google oauth in drf

- Add client id and secret to `.env` file and `settings.py`:
    ```env
    GOOGLE_OAUTH_CLIENT_ID=myClientID
    GOOGLE_OAUTH_CLIENT_SECET=myClientSecret
    ```
    ```python
    # in settings.py
    GOOGLE_OAUTH_CLIENT_ID = config('GOOGLE_OAUTH_CLIENT_ID')
    GOOGLE_OAUTH_CLIENT_SECET = config('GOOGLE_OAUTH_CLIENT_SECET')
    ```

- Install gogole authentication library:
    ```bash
    pip install google-auth
    ```

- Head to `views.py` and import the following:

    ```python
    from django.conf import settings
    from google.auth.transport import requests as google_requests
    from google.oauth2 import id_token
    from .models import CustomUser
    from rest_framework import status
    from rest_framework_simplejwt.tokens import RefreshToken
    from rest_framework.response import Response
    from rest_framework.decorators import api_view,permission_classes
    ```

### 6. Create Google Auth View    

- Inside `views.py`, define the `google_auth` view:
    ```python
    @api_view(["POST"])
    def google_auth(request):
    ```

- First, extract the token from the request body:
    ```python
    token = request.data.get("token")
    if not token:
        return Response({"error": "Token not provided","status":False}, status=status.HTTP_400_BAD_REQUEST)
    ```

- Wrap everything in a `try/except` block to handle invalid tokens:
    ```python
    try:
        # Code goes here
    except ValueError:
        return Response({"error": "Invalid token","status":False}, status=status.HTTP_400_BAD_REQUEST)
    ```

- Verify the token using Google’s `id_token.verify_oauth2_token` method:
    ```python
    id_info = id_token.verify_oauth2_token(
        token, 
        google_requests.Request(), 
        settings.GOOGLE_OAUTH_CLIENT_ID
    )
    ```

- Extract user information from Google response:
    ```python
    email = id_info['email']
    first_name = id_info.get('given_name', '')
    last_name = id_info.get('family_name', '')
    profile_pic_url = id_info.get('picture', '')
    ```

- Check if a user already exists with this email:  
  - If not, create a new one.  
  - If yes, confirm they registered with Google.  
    ```python
    user, created = CustomUser.objects.get_or_create(email=email)
    if created:
        user.set_unusable_password()
        user.first_name = first_name
        user.last_name = last_name
        user.registration_method = 'google'
        user.save()
    else:
        if user.registration_method != 'google':
            return Response({
                "error": "User needs to sign in through email",
                "status": False
            }, status=status.HTTP_403_FORBIDDEN)
    ```

- Generate JWT tokens for the authenticated user:
    ```python
    refresh = RefreshToken.for_user(user)
    return Response(
        {
            "tokens": {
                "access": str(refresh.access_token),
                "refresh": str(refresh),
            }
            "status": True
        },
        status=status.HTTP_200_OK
    )
    ```

---

### Full `google_auth` view

```python
@api_view(["POST"])
def google_auth(request):
    token = request.data.get("token")
    if not token:
        return Response({"error": "Token not provided","status":False}, status=status.HTTP_400_BAD_REQUEST)

    try:
        id_info = id_token.verify_oauth2_token(
            token, 
            google_requests.Request(), 
            settings.GOOGLE_OAUTH_CLIENT_ID
        )

        email = id_info['email']
        first_name = id_info.get('given_name', '')
        last_name = id_info.get('family_name', '')
        profile_pic_url = id_info.get('picture', '')

        user, created = CustomUser.objects.get_or_create(email=email)
        if created:
            user.set_unusable_password()
            user.first_name = first_name
            user.last_name = last_name
            user.registration_method = 'google'
            user.save()
        else:
            if user.registration_method != 'google':
                return Response({
                    "error": "User needs to sign in through email",
                    "status": False
                }, status=status.HTTP_403_FORBIDDEN)

        refresh = RefreshToken.for_user(user)
        return Response(
            {
                "tokens": {
                    "access": str(refresh.access_token),
                    "refresh": str(refresh),
                }
                "status": True
            },
            status=status.HTTP_200_OK
        )

    except ValueError:
        return Response({"error": "Invalid token","status":False}, status=status.HTTP_400_BAD_REQUEST)
```

# Google OAuth Frontend Implementation

This guide walks you through creating a simple HTML frontend that integrates with your Django REST Framework API for Google OAuth authentication.

## 1. Create Basic HTML Structure

- Create an HTML file (e.g., `index.html`) with the basic structure:
    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>Sign in with Google</title>
    </head>
    <body>
      <div class="card">
        <h2>Welcome</h2>
        <p>Sign in to your account</p>
      </div>
    </body>
    </html>
    ```

## 2. Add Google Sign-In Script

- Include the Google Sign-In JavaScript library in the `<head>` section:
    ```html
    <script src="https://accounts.google.com/gsi/client" async defer></script>
    ```

## 3. Add CSS Styling

- Add styling to make the page look professional. Place this in the `<head>` section:
    ```html
    <style>
      body {
        background: linear-gradient(to bottom, #111827, #1f2937);
        font-family: sans-serif;
        color: white;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        margin: 0;
      }
      .card {
        background-color: #1f2937;
        padding: 2rem;
        border-radius: 0.5rem;
        box-shadow: 0 4px 6px rgba(0,0,0,0.2);
        width: 100%;
        max-width: 400px;
        text-align: center;
      }
      .google-button {
        display: flex;
        justify-content: center;
        margin-top: 1rem;
      }
      .loading, .error, .success {
        margin-top: 1rem;
        font-size: 0.9rem;
      }
      .error {
        color: red;
      }
      .success {
        color: green;
      }
      .token-display {
        background-color: #374151;
        padding: 1rem;
        border-radius: 0.25rem;
        margin-top: 1rem;
        word-break: break-all;
        font-family: monospace;
        font-size: 0.75rem;
        text-align: left;
      }
    </style>
    ```

## 4. Add HTML Elements for Google Sign-In

- Update the body content to include containers for the Google button and status messages:
    ```html
    <div class="card">
      <h2>Welcome</h2>
      <p>Sign in to your account</p>
      <div id="googleSignInDiv" class="google-button"></div>
      <div id="loading" class="loading" style="display: none;">Signing in…</div>
      <div id="error" class="error" style="display: none;"></div>
      <div id="success" class="success" style="display: none;"></div>
      <div id="tokenDisplay" class="token-display" style="display: none;"></div>
      <p style="font-size: 0.75rem; margin-top: 2rem;">
        By signing in, you agree to our
        <a href="#" style="color: #3b82f6;">Terms of Service</a> and
        <a href="#" style="color: #3b82f6;">Privacy Policy</a>.
      </p>
    </div>
    ```

## 5. Add JavaScript Configuration

- Add the JavaScript code before the closing `</body>` tag:

### 5.1. Define API Configuration and DOM Elements

- Define your API endpoint and get references to DOM elements:
    ```javascript
    <script>
      const api = "http://127.0.0.1:8000"; // Update with your server URL
      const loadingEl = document.getElementById("loading");
      const errorEl = document.getElementById("error");
      const successEl = document.getElementById("success");
      const tokenDisplayEl = document.getElementById("tokenDisplay");
    </script>
    ```

### 5.2. Create the Callback Function

- This function handles the response from Google after successful authentication:
    ```javascript
    function handleCallbackResponse(response) {
      console.log("Response received:", response);
      
      // Show loading state
      loadingEl.style.display = "block";
      errorEl.style.display = "none";
      successEl.style.display = "none";
      tokenDisplayEl.style.display = "none";
      
      // Prepare form data
      const formData = new FormData();
      formData.append("token", response.credential);
      
      // Send token to your Django API
      fetch(`${api}/google_login/`, {
        method: "POST",
        body: formData,
      })
      .then(res => {
        if (!res.ok) {
          throw new Error("Login failed. Please try again.");
        }
        return res.json();
      })
      .then(data => {
        console.log("Login successful:", data);
        
        // Display success message
        successEl.textContent = "Login successful! Tokens received:";
        successEl.style.display = "block";
        
        // Display tokens in the div
        const tokenInfo = {
          tokens: data.tokens,
          full_response: data
        };
        
        tokenDisplayEl.innerHTML = `
          <strong>Access Token:</strong><br>
          ${tokenInfo.tokens || 'Not found'}<br><br>
          <strong>Full Response:</strong><br>
          ${JSON.stringify(data, null, 2)}
        `;
        tokenDisplayEl.style.display = "block";
      })
      .catch(err => {
        console.error("Login error:", err);
        errorEl.textContent = "An unexpected error occurred. Please try again.";
        errorEl.style.display = "block";
      })
      .finally(() => {
        loadingEl.style.display = "none";
      });
    }
    ```

### 5.3. Initialize Google Sign-In

- Add the initialization code that runs when the page loads:
    ```javascript
    window.onload = () => {
      if (window.google && window.google.accounts) {
        window.google.accounts.id.initialize({
          client_id: "YOUR_GOOGLE_CLIENT_ID", // Replace with your actual client ID
          callback: handleCallbackResponse
        });
        
        window.google.accounts.id.renderButton(
          document.getElementById("googleSignInDiv"),
          { 
            theme: "outline", 
            size: "large",
            text: "sign_in_with",
            shape: "rectangular"
          }
        );
      } else {
        document.getElementById("googleSignInDiv").innerHTML = 
          "Google script not loaded. Please refresh the page.";
      }
    };
    ```

## 6. Complete HTML File

- Here's the complete HTML file with all components:
    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>Sign in with Google</title>
      <script src="https://accounts.google.com/gsi/client" async defer></script>
      <style>
        body {
          background: linear-gradient(to bottom, #111827, #1f2937);
          font-family: sans-serif;
          color: white;
          display: flex;
          justify-content: center;
          align-items: center;
          height: 100vh;
          margin: 0;
        }
        .card {
          background-color: #1f2937;
          padding: 2rem;
          border-radius: 0.5rem;
          box-shadow: 0 4px 6px rgba(0,0,0,0.2);
          width: 100%;
          max-width: 400px;
          text-align: center;
        }
        .google-button {
          display: flex;
          justify-content: center;
          margin-top: 1rem;
        }
        .loading, .error, .success {
          margin-top: 1rem;
          font-size: 0.9rem;
        }
        .error {
          color: red;
        }
        .success {
          color: green;
        }
        .token-display {
          background-color: #374151;
          padding: 1rem;
          border-radius: 0.25rem;
          margin-top: 1rem;
          word-break: break-all;
          font-family: monospace;
          font-size: 0.75rem;
          text-align: left;
        }
      </style>
    </head>
    <body>
      <div class="card">
        <h2>Welcome</h2>
        <p>Sign in to your account</p>
        <div id="googleSignInDiv" class="google-button"></div>
        <div id="loading" class="loading" style="display: none;">Signing in…</div>
        <div id="error" class="error" style="display: none;"></div>
        <div id="success" class="success" style="display: none;"></div>
        <div id="tokenDisplay" class="token-display" style="display: none;"></div>
        <p style="font-size: 0.75rem; margin-top: 2rem;">
          By signing in, you agree to our
          <a href="#" style="color: #3b82f6;">Terms of Service</a> and
          <a href="#" style="color: #3b82f6;">Privacy Policy</a>.
        </p>
      </div>
      <script>
        const api = "http://127.0.0.1:8000"; // Update with your server URL
        const loadingEl = document.getElementById("loading");
        const errorEl = document.getElementById("error");
        const successEl = document.getElementById("success");
        const tokenDisplayEl = document.getElementById("tokenDisplay");
        
        function handleCallbackResponse(response) {
          console.log("Response received:", response);
          
          loadingEl.style.display = "block";
          errorEl.style.display = "none";
          successEl.style.display = "none";
          tokenDisplayEl.style.display = "none";
          
          const formData = new FormData();
          formData.append("token", response.credential);
          
          fetch(`${api}/google_login/`, {
            method: "POST",
            body: formData,
          })
          .then(res => {
            if (!res.ok) {
              throw new Error("Login failed. Please try again.");
            }
            return res.json();
          })
          .then(data => {
            console.log("Login successful:", data);
            
            successEl.textContent = "Login successful! Tokens received:";
            successEl.style.display = "block";
            
            // Display tokens in the div
            const tokenInfo = {
            tokens: data.tokens,
            full_response: data
            };
            
            tokenDisplayEl.innerHTML = `
            <strong>Access Token:</strong><br>
            ${tokenInfo.tokens || 'Not found'}<br><br>
            <strong>Full Response:</strong><br>
            ${JSON.stringify(data, null, 2)}
            `;
            tokenDisplayEl.style.display = "block";
          })
          .catch(err => {
            console.error("Login error:", err);
            errorEl.textContent = "An unexpected error occurred. Please try again.";
            errorEl.style.display = "block";
          })
          .finally(() => {
            loadingEl.style.display = "none";
          });
        }
        
        window.onload = () => {
          if (window.google && window.google.accounts) {
            window.google.accounts.id.initialize({
              client_id: "YOUR_GOOGLE_CLIENT_ID", // Replace with your actual client ID
              callback: handleCallbackResponse
            });
            
            window.google.accounts.id.renderButton(
              document.getElementById("googleSignInDiv"),
              { 
                theme: "outline", 
                size: "large",
                text: "sign_in_with",
                shape: "rectangular"
              }
            );
          } else {
            document.getElementById("googleSignInDiv").innerHTML = 
              "Google script not loaded. Please refresh the page.";
          }
        };
      </script>
    </body>
    </html>
    ```

## 7. Test the code