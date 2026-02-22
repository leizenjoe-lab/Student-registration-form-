# Student-registration-form-<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Registration Form</title>

    <!-- Bootstrap 5 CSS CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">
    <div class="card shadow p-4">
        <h2 class="text-center mb-4">Registration Form</h2>

        <!-- Alerts -->
        <div id="alertPlaceholder"></div>

        <form id="registrationForm" class="needs-validation" novalidate>

            <!-- Full Name -->
            <div class="mb-3">
                <label for="fullname" class="form-label">Full Name</label>
                <input type="text" class="form-control" id="fullname" name="fullname" required>
                <div class="invalid-feedback">
                    Please enter your full name.
                </div>
            </div>

            <!-- Email -->
            <div class="mb-3">
                <label for="email" class="form-label">Email</label>
                <input type="email" class="form-control" id="email" name="email" required>
                <div class="invalid-feedback">
                    Please enter a valid email.
                </div>
            </div>

            <!-- Password -->
            <div class="mb-3">
                <label for="password" class="form-label">Password</label>
                <input type="password" class="form-control" id="password" name="password" required minlength="6">
                <div class="invalid-feedback">
                    Please enter a password (at least 6 characters).
                </div>
            </div>

            <!-- Age -->
            <div class="mb-3">
                <label for="age" class="form-label">Age</label>
                <input type="number" class="form-control" id="age" name="age" min="1" required>
                <div class="invalid-feedback">
                    Please enter a valid age.
                </div>
            </div>

            <!-- Date of Birth -->
            <div class="mb-3">
                <label for="dob" class="form-label">Date of Birth</label>
                <input type="date" class="form-control" id="dob" name="dob" required>
                <div class="invalid-feedback">
                    Please select your date of birth.
                </div>
            </div>

            <!-- Gender -->
            <div class="mb-3">
                <label class="form-label">Gender</label><br>
                <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" name="gender" value="Male" required>
                    <label class="form-check-label">Male</label>
                </div>
                <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" name="gender" value="Female">
                    <label class="form-check-label">Female</label>
                </div>
                <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" name="gender" value="Other">
                    <label class="form-check-label">Other</label>
                </div>
                <div class="invalid-feedback d-block">
                    Please select your gender.
                </div>
            </div>

            <!-- Hobbies -->
            <div class="mb-3">
                <label class="form-label">Hobbies</label><br>
                <div class="form-check">
                    <input class="form-check-input" type="checkbox" value="Reading" name="hobbies">
                    <label class="form-check-label">Reading</label>
                </div>
                <div class="form-check">
                    <input class="form-check-input" type="checkbox" value="Sports" name="hobbies">
                    <label class="form-check-label">Sports</label>
                </div>
                <div class="form-check">
                    <input class="form-check-input" type="checkbox" value="Music" name="hobbies">
                    <label class="form-check-label">Music</label>
                </div>
            </div>

            <!-- Country -->
            <div class="mb-3">
                <label for="country" class="form-label">Country</label>
                <select class="form-select" id="country" name="country" required>
                    <option value="">--Select Country--</option>
                    <option>Kenya</option>
                    <option>Uganda</option>
                    <option>Tanzania</option>
                    <option>Rwanda</option>
                </select>
                <div class="invalid-feedback">
                    Please select your country.
                </div>
            </div>

            <!-- Profile Picture -->
            <div class="mb-3">
                <label for="profilepic" class="form-label">Profile Picture</label>
                <input class="form-control" type="file" id="profilepic" name="profilepic" accept="image/*">
            </div>

            <!-- Submit Button -->
            <div class="d-grid">
                <button type="submit" class="btn btn-primary">Submit</button>
            </div>

        </form>
    </div>
</div>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
<script>
(() => {
    'use strict'
    const form = document.getElementById('registrationForm');
    const alertPlaceholder = document.getElementById('alertPlaceholder');

    const showAlert = (message, type) => {
        alertPlaceholder.innerHTML = `
            <div class="alert alert-${type} alert-dismissible fade show mt-2" role="alert">
                ${message}
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>`;
    }

    form.addEventListener('submit', function(event) {
        event.preventDefault();
        event.stopPropagation();
        form.classList.add('was-validated');

        if (form.checkValidity()) {
            showAlert('Registration successful! 🎉', 'success');
            form.reset();
            form.classList.remove('was-validated');
        } else {
            showAlert('Please fill out all required fields correctly.', 'danger');
        }
    }, false);
})();
</script>

</body>
</html>
