# Bijli Buddy ☀️

A website I'm building for a local business that plans to start a solar panel maintenance service.

The idea behind Bijli Buddy is simple: make it easier for people with solar installations to find maintenance services and get in touch with the service provider.

This is one of my first real-world client projects, where I'm learning to turn an actual business requirement into a working website.

## What is Bijli Buddy?

Bijli Buddy is a planned solar panel maintenance agency. The website is being developed to give the business an online presence and help potential customers learn about its services.

## What I've Worked On

- Building the website and its overall layout.
- Designing sections to introduce the business and its services.
- Making the website responsive for mobile and desktop users.
- Working on ways for potential customers to contact the business.
- Making changes based on the client's requirements.

## Tech Stack

*I'll update this section as the project develops.*
This site is plain vanilla web tech, with no framework and no backend.

Frontend

HTML5: a single index.html file with semantic sections (header, main, footer, <details> for the FAQ).
JavaScript (vanilla ES5-style): all in one inline <script> in an IIFE. It handles:
the savings calculator (sliders, chips, ₹ formatting with toLocaleString("en-IN"))
plan selection and the booking form
smooth scrolling and form validation

Styling

Plain CSS in a <style> block, with no Tailwind or Bootstrap.
CSS variables on :root for the colour palette and fonts.
CSS Grid and Flexbox for layout.
Media queries at 960px and 680px for responsiveness.
Google Fonts: Bricolage Grotesque (headings) and DM Sans (body).
Inline SVG icons, similar in style to Lucide icons.
Images (hero and before/after) are base64-embedded directly in the HTML.

Backend

None. Nothing runs on a server. The booking form builds a message and opens WhatsApp through a wa.me link with the details URL-encoded, and the phone and floating buttons use tel: links.

## What I'm Learning From This Project

Since this is a real client project, I'm learning things beyond just writing code:

- Understanding what a client actually needs.
- Turning ideas into website features.
- Reading and modifying AI-generated code.
- Finding solutions when something doesn't work.
- Testing and preparing a website for deployment.

## Future Plans

As the business develops, I'd like to explore adding:

- Online service booking.
- Customer enquiry management.
- A dashboard for managing service requests.
- Maintenance scheduling.
- Customer feedback and reviews.

## Current Status

Website development is in progress. The business is still in its planning stage, and the website will go live once everything is ready.

---

**Built as a real-world client project while learning web development and working with AI-assisted development tools.**
