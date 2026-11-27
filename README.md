# HTML Template Integration in Django

## Step 1: Create the Static Folder

### What are static files?

Static files are files such as CSS, JavaScript, images, fonts and libraries used to design and add functionality to a web application. Django uses the `static` folder to store and access these files.

- Create a folder named `static` inside the Guest application.
- Create subfolders based on the modules of the project:
  - **Admin:** Stores static files required for the Admin module.
  - **Main:** Stores common static files for Guest, User and other modules to maintain a consistent user interface (UI).

**Folder structure:**

```text
Guest/
└── static/
    ├── Admin/
    └── Main/
```

## Step 2: Download the Templates

- Download suitable HTML templates from [ThemeWagon](https://themewagon.com/) or any other template website.
- Extract the downloaded ZIP files.
- Copy the extracted files into their respective folders (`Admin` or `Main`).
- Maintain the original folder structure to avoid broken file paths.

## Step 3: Integrate the Admin Template

1. Open the `index.html` file from `Guest/static/Admin/`.
2. Copy the entire HTML code.
3. Paste the copied code into the Admin homepage HTML file inside the Admin application's templates folder.
4. Add the following Django template tag at the top of the HTML file:

   ```django
   {% load static %}
   ```

   This loads Django's static template tag library, allowing us to generate URLs for static files.

5. Update all local CSS, JavaScript and image paths using the following syntax:

   ```django
   {% static 'Admin/existingpath' %}
   ```

### CSS Example

**Before:**

```html
<link href="css/style.css" rel="stylesheet">
```

**After:**

```html
<link href="{% static 'Admin/css/style.css' %}" rel="stylesheet">
```

### JavaScript Example

```html
<script src="{% static 'Admin/js/main.js' %}"></script>
```

### Image Example

```html
<img src="{% static 'Admin/img/logo.png' %}" alt="Logo">
```

## Step 4: Integrate the Guest Template

1. Create an `index.html` file inside the Guest application's templates folder.
2. Open the `index.html` file from `Guest/static/Main/`.
3. Copy the entire HTML code and paste it into the newly created `index.html` file.
4. Add `{% load static %}` at the top of the HTML file.
5. Update all local CSS, JavaScript and image paths using the `Main` folder.

   **Example:**

   ```html
   <link href="{% static 'Main/css/style.css' %}" rel="stylesheet">
   ```

6. Create the corresponding view and URL to display the index page, if not already configured.

## Step 5: Run and Verify

Run the Django project using:

```bash
python manage.py runserver
```

Open the respective homepage and verify that all CSS, JavaScript, images and other static files are loading correctly.

## Important Points

- Static files are stored inside the `static` folder, while renderable HTML files are stored inside the `templates` folder.
- Make sure `STATIC_URL = '/static/'` is configured in `settings.py` and both `Guest` and `django.contrib.staticfiles` are included in `INSTALLED_APPS`.
- Only modify local static file paths. External links and CDN links do not require the static tag.
- Use the correct folder names, file names and paths from the downloaded template.
- Use the `{% url %}` tag for navigation between Django pages.
