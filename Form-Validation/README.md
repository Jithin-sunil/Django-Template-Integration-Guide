# HTML Form Validation in Django

HTML validation checks user input in the browser before form submission. This beginner-friendly registration example uses native HTML validation and a small script for DOB.

## 1. Validation Attributes

| Attribute | Purpose |
| --- | --- |
| `required` | Makes a field mandatory. |
| `placeholder` | Displays an input hint; does not validate. |
| `pattern` | Checks input against a regular expression. |
| `title` | Describes the expected format. |
| `minlength` / `maxlength` | Minimum and maximum text length. |
| `min` / `max` | Minimum and maximum numeric or date value. |
| `type` | Specifies input type, such as email or date. |
| `accept` | Filters file choices; does not guarantee file type. |

## 2. Naming Conventions

| Prefix | Example |
| --- | --- |
| txt_ | txt_name |
| sel_ | sel_district |
| rd_ | rd_gender |
| file_ | file_photo |
| btn_ | btn_submit |
| chk_ | chk_terms |

## 3. Complete Registration Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Registration Form</title>
</head>
<body>
    <form method="POST" enctype="multipart/form-data">
        <table border="1" align="center" cellpadding="10">
            <tr><th colspan="2">Registration Form</th></tr>
            <!-- Name -->
            <tr>
                <td>Name</td>
                <td>
                    <input type="text" name="txt_name" placeholder="Enter your name" pattern="[A-Za-z ]{3,50}" title="Enter 3 to 50 letters and spaces" required>
                </td>
            </tr>

            <!-- Email -->
            <tr>
                <td>Email</td>
                <td>
                    <input type="email" name="txt_email" placeholder="Enter your email" required>
                </td>
            </tr>

            <!-- Contact -->
            <tr>
                <td>Contact</td>
                <td>
                    <input type="tel" name="txt_contact" placeholder="Enter mobile number" pattern="[6-9][0-9]{9}" title="Enter a valid 10-digit mobile number" required>
                </td>
            </tr>

            <!-- Address -->
            <tr>
                <td>Address</td>
                <td>
                    <textarea name="txt_address" placeholder="Enter your address" minlength="10" maxlength="250" required></textarea>
                </td>
            </tr>

            <!-- District -->
            <tr>
                <td>District</td>
                <td>
                    <select name="sel_district" required>
                        <option value="">-- Select District --</option>
                        <option value="1">Ernakulam</option>
                        <option value="2">Kottayam</option>
                        <option value="3">Thrissur</option>
                    </select>
                </td>
            </tr>

            <!-- Place -->
            <tr>
                <td>Place</td>
                <td>
                    <select name="sel_place" required>
                        <option value="">-- Select Place --</option>
                        <option value="1">Kochi</option>
                        <option value="2">Aluva</option>
                        <option value="3">Kakkanad</option>
                    </select>
                </td>
            </tr>

            <!-- Photo -->
            <tr>
                <td>Photo</td>
                <td>
                    <input type="file" name="file_photo" accept=".jpg,.jpeg,.png" required>
                </td>
            </tr>

            <!-- Proof -->
            <tr>
                <td>Proof</td>
                <td>
                    <input type="file" name="file_proof" accept=".pdf,.jpg,.jpeg,.png" required>
                </td>
            </tr>

            <!-- Gender -->
            <tr>
                <td>Gender</td>
                <td>
                    <label><input type="radio" name="rd_gender" value="Male" required> Male</label>
                    <label><input type="radio" name="rd_gender" value="Female"> Female</label>
                    <label><input type="radio" name="rd_gender" value="Other"> Other</label>
                </td>
            </tr>

            <!-- Date of Birth -->
            <tr>
                <td>Date of Birth</td>
                <td>
                    <input type="date" name="txt_dob" id="txt_dob" required>
                </td>
            </tr>

            <!-- Password -->
            <tr>
                <td>Password</td>
                <td>
                    <input type="password" name="txt_password" placeholder="Enter your password"
                           pattern="(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9])(?=.*[@#$!%*?&amp;]).{8,20}"
                           title="Use 8-20 characters with uppercase, lowercase, number and special character" required>
                </td>
            </tr>
            <tr>
                <td colspan="2" align="center">
                    <input type="submit" name="btn_submit" value="Register">
                    <input type="reset" name="btn_reset" value="Reset">
                </td>
            </tr>
        </table>
    </form>
    <script>
        let today = new Date();
        today.setMinutes(today.getMinutes() - today.getTimezoneOffset());
        document.getElementById("txt_dob").max =
            today.toISOString().split("T")[0];
    </script>
</body>
</html>
```

## 4. Understanding Patterns

| Pattern | Meaning |
| --- | --- |
| `[A-Za-z ]{3,50}` | 3–50 English letters or spaces. |
| `[6-9][0-9]{9}` | 10-digit Indian mobile number starting with 6–9. |
| `[0-9]{6}` | Exactly six digits. |
| `(?=.*[A-Z])` | At least one uppercase letter. |
| `(?=.*[a-z])` | At least one lowercase letter. |
| `(?=.*[0-9])` | At least one digit. |
| `(?=.*[@#$!%*?&])` | At least one specified special character. |
| `.{8,20}` | 8–20 characters. |

## 5. DOB Validation

The script gets today's local date, formats it as YYYY-MM-DD and sets the maximum allowed date dynamically to prevent future dates.

## 6. Min and Max Example

```html
<input type="number" name="txt_age" min="18" max="60" required>
```

## Important Points

- Avoid repeating length constraints when already specified in a pattern.
- Use an empty default dropdown value and the same name for grouped radio buttons.
- Use multipart/form-data for file uploads.
- Add `{% csrf_token %}` inside the form when integrating with Django.
- District and place options are independent sample values.
- The name and password patterns are simplified teaching examples.
- Always validate again in Django, including actual file types, dates and district/place relationships. Store passwords using Django's password hashing.
- Table layout is used for teaching; CSS layouts are preferred for production.
