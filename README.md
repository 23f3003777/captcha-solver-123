# CAPTCHA Solver Web Application

This is a single-file, responsive web application designed to present and interact with CAPTCHA challenges. Built with HTML, Tailwind CSS, and JavaScript, it allows users to solve CAPTCHAs displayed from either a default image or a provided URL. For the default CAPTCHA, it includes an "automatic solver" feature.

## Features

*   **Responsive Design**: Optimized for various screen sizes using Tailwind CSS.
*   **Dynamic Image Loading**: Displays CAPTCHA images from a `url` query parameter.
*   **Default CAPTCHA**: Falls back to `sample.png` if no `url` is provided.
*   **Interactive Solving**: Users can input their solution into a text field.
*   **Client-Side Validation**: Verifies user input against a known answer for the default `sample.png` CAPTCHA.
*   **Automatic Solver (for default CAPTCHA)**: A dedicated button to automatically fill in the correct answer for `sample.png`.
*   **Clear Feedback**: Provides immediate visual feedback on the correctness of the CAPTCHA solution.

## How to Use

1.  **Open the Application**: Simply open the `index.html` file in any modern web browser.
2.  **Default CAPTCHA**: By default, the application will display the `sample.png` image. You can either type "ADURB" and click "Verify" or click the "Solve Automatically" button.
3.  **Custom CAPTCHA**: To load a different CAPTCHA image, append a `?url=` parameter to the `index.html` file path in your browser's address bar.
    *   Example: `file:///path/to/your/index.html?url=https://example.com/some-other-captcha.png`
    *   *Note*: When a custom URL is used, the "Solve Automatically" button will be hidden, and client-side validation for an arbitrary image is not possible without advanced image recognition (OCR) or a backend service.

## Limitations

*   **Arbitrary CAPTCHA Solving**: This client-side application does not include an advanced Optical Character Recognition (OCR) engine to automatically solve unknown or arbitrary CAPTCHA images from custom URLs. The "Solve Automatically" feature is specific to the hardcoded answer for `sample.png`.
*   **Client-Side Validation for Custom Images**: For CAPTCHAs loaded via a custom `url`, the application can display the image and accept user input, but it cannot verify the correctness of the solution without a backend service that knows the CAPTCHA's answer or an integrated OCR.

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **Tailwind CSS**: For responsive and modern styling.
*   **JavaScript**: For dynamic content loading, user interaction, and client-side logic.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
