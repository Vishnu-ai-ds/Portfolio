<!-- CONTACT FORM INTEGRATION GUIDE -->

<!-- 
This file contains different options for integrating a working contact form
with your portfolio. Choose ONE option and follow the instructions.
-->

<!-- ============================================
     OPTION 1: FORMSPREE (RECOMMENDED - EASIEST)
     ============================================ -->

<!-- 
Steps:
1. Go to https://formspree.io
2. Sign up for free account
3. Create new form and enter your email
4. Copy the form ID (e.g., f/xyzabc123)
5. Replace "YOUR_FORM_ID" below with your actual form ID
6. Replace the contact-form in index.html with this version
-->

<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <div class="form-group">
        <input type="text" name="name" placeholder="Your Name" required>
    </div>
    <div class="form-group">
        <input type="email" name="email" placeholder="Your Email" required>
    </div>
    <div class="form-group">
        <input type="text" name="subject" placeholder="Subject" required>
    </div>
    <div class="form-group">
        <textarea name="message" placeholder="Your Message" rows="5" required></textarea>
    </div>
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>


<!-- ============================================
     OPTION 2: EMAIL.JS (JavaScript-Based)
     ============================================ -->

<!-- 
Steps:
1. Go to https://www.emailjs.com
2. Sign up for free
3. Create email service
4. Create email template
5. Copy Service ID and Template ID
6. Add script tag before closing </body> tag:
-->

<!-- Add this in the <head> section of your HTML -->
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/index.min.js"></script>
<script type="text/javascript">
    (function(){
        emailjs.init("YOUR_PUBLIC_KEY");
    })();
</script>

<!-- Use this contact form in index.html -->
<form class="contact-form" id="contact-form">
    <div class="form-group">
        <input type="text" id="from_name" placeholder="Your Name" required>
    </div>
    <div class="form-group">
        <input type="email" id="from_email" placeholder="Your Email" required>
    </div>
    <div class="form-group">
        <input type="text" id="subject" placeholder="Subject" required>
    </div>
    <div class="form-group">
        <textarea id="message" placeholder="Your Message" rows="5" required></textarea>
    </div>
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>

<!-- Add this JavaScript in script.js -->
<script>
    document.getElementById('contact-form').addEventListener('submit', function(e) {
        e.preventDefault();
        
        emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
            from_name: document.getElementById("from_name").value,
            from_email: document.getElementById("from_email").value,
            subject: document.getElementById("subject").value,
            message: document.getElementById("message").value
        }).then(function(response) {
            alert('Email sent successfully!');
            document.getElementById('contact-form').reset();
        }, function(error) {
            alert('Failed to send email. Please try again.');
            console.log(error);
        });
    });
</script>


<!-- ============================================
     OPTION 3: NETLIFY FORMS (If deployed on Netlify)
     ============================================ -->

<!-- 
Steps:
1. Deploy your portfolio on Netlify
2. Replace contact-form in index.html with this:
3. Netlify will automatically detect and process the form
-->

<form class="contact-form" name="contact" method="POST" netlify>
    <div class="form-group">
        <input type="text" name="name" placeholder="Your Name" required>
    </div>
    <div class="form-group">
        <input type="email" name="email" placeholder="Your Email" required>
    </div>
    <div class="form-group">
        <input type="text" name="subject" placeholder="Subject" required>
    </div>
    <div class="form-group">
        <textarea name="message" placeholder="Your Message" rows="5" required></textarea>
    </div>
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>


<!-- ============================================
     OPTION 4: STATICFORMS (EASY ALTERNATIVE)
     ============================================ -->

<!-- 
Steps:
1. Go to https://www.staticforms.xyz
2. Register and create a form
3. You'll get an Access Token
4. Use the form action with your token
-->

<form class="contact-form" action="https://api.staticforms.xyz/submit" method="POST">
    <input type="hidden" name="access_token" value="YOUR_ACCESS_TOKEN">
    
    <div class="form-group">
        <input type="text" name="name" placeholder="Your Name" required>
    </div>
    <div class="form-group">
        <input type="email" name="email" placeholder="Your Email" required>
    </div>
    <div class="form-group">
        <input type="text" name="subject" placeholder="Subject" required>
    </div>
    <div class="form-group">
        <textarea name="message" placeholder="Your Message" rows="5" required></textarea>
    </div>
    
    <input type="hidden" name="redirectTo" value="https://yoursite.com/thank-you.html">
    
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>


<!-- ============================================
     OPTION 5: BASIN (SUPER SIMPLE)
     ============================================ -->

<!-- 
Steps:
1. Go to http://basin.io
2. Get your form endpoint (just copy-paste HTML they provide)
3. Basin will email you submissions
-->

<form class="contact-form" action="https://usebasin.com/f/YOUR_FORM_ID" method="POST">
    <div class="form-group">
        <input type="text" name="name" placeholder="Your Name" required>
    </div>
    <div class="form-group">
        <input type="email" name="email" placeholder="Your Email" required>
    </div>
    <div class="form-group">
        <input type="text" name="subject" placeholder="Subject" required>
    </div>
    <div class="form-group">
        <textarea name="message" placeholder="Your Message" rows="5" required></textarea>
    </div>
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>


<!-- ============================================
     COMPARISON TABLE
     ============================================ -->

WHICH OPTION TO CHOOSE?

┌─────────────────┬──────┬────────┬────────────┬──────────────┐
│ Service         │ Free │ Setup  │ Email Conf │ Reliability  │
├─────────────────┼──────┼────────┼────────────┼──────────────┤
│ Formspree       │ Yes  │ Easy   │ Yes        │ Excellent    │
│ Email.js        │ Yes  │ Medium │ JavaScript │ Good         │
│ Netlify Forms   │ Yes  │ Easy   │ Yes        │ Excellent    │
│ StaticForms     │ Yes  │ Easy   │ Yes        │ Good         │
│ Basin           │ Yes  │ Very   │ Yes        │ Good         │
│                 │      │ Easy   │            │              │
└─────────────────┴──────┴────────┴────────────┴──────────────┘

RECOMMENDATION FOR BEGINNERS:
👉 Use FORMSPREE (Option 1) - Most reliable and easiest to set up


<!-- ============================================
     ADDITIONAL FEATURES
     ============================================ -->

<!-- Add success message display (for any option) -->

<div id="form-status" style="display: none; padding: 15px; margin-top: 20px; border-radius: 5px; text-align: center;">
    <p id="status-message"></p>
</div>

<!-- Add this CSS for styling messages -->
<style>
    #form-status.success {
        display: block;
        background: #2ecc71;
        color: white;
    }
    
    #form-status.error {
        display: block;
        background: #e74c3c;
        color: white;
    }
</style>

<!-- Enhanced JavaScript for form handling -->
<script>
    document.addEventListener('DOMContentLoaded', function() {
        const form = document.querySelector('.contact-form');
        
        if (form) {
            form.addEventListener('submit', function(e) {
                // Show loading state
                const button = form.querySelector('button[type="submit"]');
                const originalText = button.textContent;
                button.textContent = 'Sending...';
                button.disabled = true;
                
                // Reset on success (for Formspree)
                setTimeout(() => {
                    button.textContent = originalText;
                    button.disabled = false;
                }, 3000);
            });
        }
    });
</script>


<!-- ============================================
     TESTING YOUR FORM
     ============================================ -->

Testing Steps:
1. Fill out all fields with test data
2. Click "Send Message"
3. Check your email (check spam folder too!)
4. You should receive the form submission
5. Adjust as needed

Common Issues:
❌ No email received?
   - Check spam/junk folder
   - Verify access token/form ID
   - Test with service's website directly

❌ Form shows error?
   - Check browser console (F12)
   - Verify all required fields filled
   - Check your internet connection

❌ Stuck on "Sending"?
   - Clear browser cache
   - Try in incognito mode
   - Check service status


<!-- ============================================
     ADDITIONAL ENHANCEMENTS
     ============================================ -->

1. Add file upload capability:
   <input type="file" name="attachment" accept=".pdf,.doc,.docx">

2. Add spam protection (reCAPTCHA):
   - Go to google.com/recaptcha
   - Create site and get keys
   - Add script and form element

3. Add honeypot field (spam prevention):
   <input type="text" name="website" style="display: none;">

4. Add required field indicators:
   <input type="text" placeholder="Your Name *" required>

5. Add success/error messages:
   Display response in modal or notification


<!-- ============================================
     GETTING HELP
     ============================================ -->

If stuck:
1. Check service documentation
2. Review browser console errors
3. Test with sample data
4. Try different browser
5. Contact service support
6. Check online forums/Stack Overflow

Services Support Pages:
- Formspree: formspree.io/help
- EmailJS: emailjs.com/docs
- Netlify: docs.netlify.com/forms
- Basin: basin.io/docs
- StaticForms: www.staticforms.xyz

---

START WITH FORMSPREE - IT'S THE EASIEST! 🚀
