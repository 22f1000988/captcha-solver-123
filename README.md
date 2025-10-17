# Captcha Solver Application

This project provides a simple, single-file responsive web application designed to help users solve CAPTCHAs. It features a user-friendly interface built with Tailwind CSS and includes basic JavaScript logic to handle image loading and input submission.

## Features

- **Responsive Design**: Adapts to various screen sizes using Tailwind CSS.
- **Dynamic Image Loading**: Loads CAPTCHA images from a specified URL parameter or defaults to a local sample image.
- **User Input**: Provides an input field for users to enter the CAPTCHA text.
- **Basic Validation (for sample image)**: For the default `sample.png` image, it checks if the entered text is 'ADUR3'.
- **External URL Handling**: For images loaded via URL, it accepts user input but cannot perform server-side validation from the frontend.

## How to Use

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser.

2.  **Default Captcha**: By default, the application will display `sample.png`.
    *   Enter `ADUR3` (case-insensitive) into the input field and click "Submit Captcha" to see a success message.
    *   Entering any other text will result in an error message.

3.  **Load Custom Captcha Image**: You can specify a custom image URL using the `url` query parameter in the browser's address bar.
    *   Example: `file:///path/to/your/index.html?url=https://example.com/some-captcha-image.png`
    *   When an external URL is used, the application will display the image and allow you to submit text. However, frontend JavaScript cannot validate arbitrary CAPTCHA images. The result message will indicate that validation is not available for external URLs.

## Project Structure

-   `index.html`: The main HTML file containing the entire application (HTML, Tailwind CSS via CDN, and JavaScript).
-   `sample.png`: The default CAPTCHA image provided with the project.
-   `README.md`: This file.
-   `LICENSE`: The MIT License for this project.

## Technologies Used

-   **HTML5**: Structure of the web page.
-   **Tailwind CSS**: Utility-first CSS framework for styling and responsiveness.
-   **JavaScript**: For dynamic content loading, input handling, and basic validation.

## Development

No build steps are required. Simply open `index.html` in your browser. Ensure `sample.png` is in the same directory as `index.html` for the default image to load correctly.

Feel free to modify or extend this application as needed!
