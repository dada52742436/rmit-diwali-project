# programming-project-1

To setup application:
* Install pypi packages `Django`, `google-generativeai`, `django-admin-sortable`
* Run `python manage.py migrate` in `diwali`
* Run `npm install` in `react`
* Run `npm install @google/generative-ai` in `react`
* Run `npm install scroll-into-view` in `react`
* Set `GOOGLE_API_KEY` in your environment (get a key from https://ai.google.dev)

As default setting are using for deployment, for Build application locally:
* Go to `diwali/settings.py` set `DEBUG = True`
* Set an `.env` in root repo with `REACT_APP_BACKEND=''`

To run application:
* Run `python manage.py runserver` to create a admin account
* Run `python manage.py runserver` 
* Run `HTTPS=true npm run start` in `react`
* Navigate to https://localhost:3000 and bypass https warning


## Hosting on Azure

* Fork this repo.  DO NOT just use this one
* Create Static Web App for frontend.  Set it to deploy your fork.
* Create Web App (not Static Web App) for backend.
* Set the following in Settings/Environment variables

```
FRONTEND=<url of frontend Static Web App>
SECRET_KEY=<a random password>
```
* Under Deployment/Deployment Center, set this app to also deploy your fork.
* Wait for the app to finish deploying.  Open Development Tools/SSH.
It should log you in and start you in a randomly-named subdirectory of `/tmp`.
If it does not log you in, or you start in `/home`, close the tab, wait a few minutes, and try again.
Once you're in, run:
```
python3 manage.py migrate
python3 manage.py createsuperuser
```
Follow the prompts to create an admin account.
* Go back to the frontend static web app.
Under settings/configuration/snippets, add a snippet called `config` with the following code
```
<script>
window.BACKEND="https://<url of backend Web App>";
window.GOOGLE_API_KEY="<your Gemini key>";
</script>
```

**NOTE THAT THE API KEY IS INSECURE AND WILL BE VISIBLE TO ANYONE WHO VISITS THE WEBSITE**




