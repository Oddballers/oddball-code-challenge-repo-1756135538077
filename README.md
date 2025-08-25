# oddball-code-challenge-repo-1756135538077

# Coding Challenge

## Problem Description
Welcome to the coding challenge for the Fullstack Engineer position at Wilcore, [Your Name]! In this challenge, you will build a simple form that allows users to input their information and submit it through a secure API. This project will test your skills in both React for the front end and Ruby on Rails for the back end.

The form you will implement should include fields for the user's name, email, and a message. It should validate the input, ensuring that all fields are filled out correctly before submission. The form will use a JSON API to send the data to the backend, which will simulate storing the data and responding with a success message.

## Requirements
- Build a React application that includes:
  - A form with fields for name, email, and message.
  - Client-side validation for the input fields.
  - A submit button that sends the data to a backend API.
  
- Develop a Ruby on Rails API that:
  - Receives the submitted form data.
  - Simulates saving the data (You do not need to implement a database).
  - Returns a success message upon receiving the data.

## Technical Specifications
- Use React for the front-end application.
- Use Ruby on Rails to create a simple REST API.
- Ensure the form is accessible and adheres to basic accessibility guidelines (e.g., labels for inputs).
- Implement error handling for the form submission.
- Use Git for version control. Make sure to commit your changes with meaningful messages.
  
### Starter Code Files
**1. React Frontend - `App.js`**
```javascript
import React, { useState } from 'react';

const App = () => {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [message, setMessage] = useState('');
    const [error, setError] = useState(null);
    const [success, setSuccess] = useState(null);

    const handleSubmit = async (e) => {
        e.preventDefault();
        setError(null);

        if (!name || !email || !message) {
            setError('All fields are required');
            return;
        }

        try {
            const response = await fetch('http://localhost:3000/api/submit', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({ name, email, message })
            });

            if (!response.ok) {
                throw new Error('Network response was not ok');
            }

            const data = await response.json();
            setSuccess(data.message);
            setName('');
            setEmail('');
            setMessage('');
        } catch (error) {
            setError('Failed to submit the form');
        }
    };

    return (
        <div>
            <h1>Contact Us</h1>
            <form onSubmit={handleSubmit}>
                <label htmlFor="name">Name:</label>
                <input id="name" value={name} onChange={e => setName(e.target.value)} />
                
                <label htmlFor="email">Email:</label>
                <input id="email" type="email" value={email} onChange={e => setEmail(e.target.value)} />

                <label htmlFor="message">Message:</label>
                <textarea id="message" value={message} onChange={e => setMessage(e.target.value)} />
                
                <button type="submit">Submit</button>
            </form>
            {error && <p style={{ color: 'red' }}>{error}</p>}
            {success && <p style={{ color: 'green' }}>{success}</p>}
        </div>
    );
};

export default App;
```

**2. Rails API - `routes.rb`**
```ruby
Rails.application.routes.draw do
  post '/api/submit', to: 'form#submit'
end
```

**3. Rails Controller - `form_controller.rb`**
```ruby
class FormController < ApplicationController
  def submit
    # Simulate saving data
    render json: { message: 'Form submitted successfully!' }, status: :ok
  end
end
```

## Evaluation Criteria
- **Functionality**: Does the form function as intended? Can the user input data and submit it successfully?
- **Code Quality**: Is the code well-structured and easy to understand? Are best practices followed?
- **Error Handling**: Are potential errors handled gracefully, both on the client and server sides?
- **Accessibility**: Does the form adhere to basic accessibility practices?
- **Version Control**: Are commits made with clear, meaningful messages?

## Submission Instructions
1. Complete the coding challenge within 90 minutes.
2. Use Git to track your changes and commit your code regularly.
3. Once finished, push the code to a GitHub repository.
4. Share the link to your repository with us for review.

Good luck, [Your Name]! We look forward to seeing your solution!