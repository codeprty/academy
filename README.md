# BigDrop Academy Website

> **Course project:** This website was built as an assignment for a *Front-End Web Development* course. It is a prototype for learning purposes and is not intended for commercial use or production deployment.

A website for a fictional IT training centre that showcases its courses, with a course search, tabbed schedules and a validated lead registration form. Built with HTML, CSS, JavaScript and jQuery.

**Live demo:** https://codeprty.github.io/academy/

## About the Project

BigDrop Academy is a fictional IT centre offering courses such as Programming in Java, .NET Programming, Microsoft Office and Web Page Creation with HTML. The brief was to design and build a sustainable, lightweight website for it.

## Features

- **Shared layout:** consistent header, footer and multi-level dropdown navigation across all pages
- **Course listing:** filter courses by category and search by keyword (jQuery)
- **Course details and schedules:** tabbed sections (Structure / Schedule) and expandable content panels for each course
- **Testimonial slider:** auto-rotating alumni testimonials on the home page
- **Lead registration form:** client-side validation with inline error messages, and Ajax (`fetch`) submission that redirects to a thank-you page once connected to an endpoint (see [Form Setup](#form-setup-optional))
- **Supporting pages:** About Us, Contact Us, Sitemap, Privacy Policy, and a simple admin page for managing leads

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6)
- jQuery 3.6.0 (loaded from CDN)
- Tools: Visual Studio Code, Git and GitHub

## Sustainable Design Approach

- No frameworks or heavy libraries; only jQuery is used, for tabs, expandable panels and course filtering
- SVG illustrations where possible, to keep image sizes small
- A single stylesheet and a single script file, to keep server requests to a minimum
- Client-side form validation runs first, so invalid data never triggers a server request

## Project Structure

```
academy/
├── index.html
├── about-us.html
├── contact-us.html
├── course-list.html
├── java-course.html
├── java-schedule.html
├── dotnet-course.html
├── dotnet-schedule.html
├── html-course.html
├── html-schedule.html
├── lead-form.html
├── thank-you.html
├── admin.html
├── privacy-policy.html
├── sitemap.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
└── images/
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/codeprty/academy.git
   ```
2. Open the `academy` folder in Visual Studio Code.
3. Install the **Live Server** extension, right-click `index.html` and choose **Open with Live Server**.

You can also open `index.html` directly in a browser. No build step or installation is required.

## Form Setup (Optional)

The lead registration form validates every field in the browser, then sends the data with Ajax (`fetch`). Because this is a prototype, the submission URL is a placeholder, so the form is **not connected to a live endpoint** and no data is collected. A valid submission will show a "Submission failed" message.

To try the full flow with your own endpoint:

1. Create a free form at [Formspree](https://formspree.io) and copy your form ID.
2. In `js/script.js`, replace `YOUR_FORM_ID` in the `fetch` URL:
   ```js
   fetch('https://formspree.io/f/YOUR_FORM_ID', {
   ```
3. Submit the form. On success, you will redirected to the thank-you page.

## Known Limitations

- The lead form is not connected to a backend, so submissions are not stored.
- The admin page is a static layout only and has no authentication or data.

## Author

**Voon**
[GitHub](https://github.com/codeprty)