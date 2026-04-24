DOCTOR — Static Website (FIXED)
================================

WHAT'S INSIDE
-------------
  index.html       Home (with working Appointment form, working FAQ, working blog Read More buttons)
  about.html       About
  services.html    Services
  doctors.html     Our doctors
  contact.html     Contact / Book (working form -> emails to your inbox)
  blog.html        Blog index page (6 articles)
  blog-1.html ... blog-6.html  Individual blog articles
  thanks.html      Thank-you page after a form submission
  styles.css       All styles
  assets/          (drop your existing images in here — see below)


HOW TO RUN IT
-------------
1) Put your existing images into the assets/ folder (same image names as before):
       hero-doctors.png
       doctor-appointment.png
       doctor-faq.png
       news-1.jpg, news-2.jpg, news-3.jpg
       patient-1.jpg, patient-2.jpg, patient-3.jpg
       doctor-1.jpg .. doctor-4.jpg
       clinic-interior.jpg

2) Just open index.html in any browser, OR upload all files to any web host
   (Hostinger, Namecheap, GitHub Pages, Netlify drop, cPanel, etc.).


WHAT WAS FIXED
--------------
1) APPOINTMENT FORM (home page)
   - The static "Tue 11, Nov / Not Available" panel was replaced with a real
     working form: name, email, phone, department, date, visit type, time slot,
     and reason for visit.
   - All time slots are now clickable and selectable.
   - Date defaults to tomorrow and won't allow past dates.
   - Clicking "Confirm Appointment" sends the booking straight to your email
     at communitybuilder2024@gmail.com.

2) FAQ (home page)
   - The 4 telemedicine questions were replaced with 6 medical-clinic
     questions (booking, insurance, what to bring, telemedicine, refills, hours).
   - Click any question to expand the answer; click again to close.
   - Only one answer is open at a time.

3) BLOG / "Read More" buttons (home page)
   - Each "Read More" now opens a full blog article in a new page.
   - A new "Blog" page (blog.html) is added with 6 health articles.
   - "View all articles" button at the bottom of the home blog section.
   - "Blog" link added to the main nav and footer.

4) CONTACT FORM (contact.html)
   - The mailto/WhatsApp buttons were replaced with a real submit button.
   - On submit, the entry is sent straight to your inbox at
     communitybuilder2024@gmail.com — no email app, no WhatsApp.

5) DESIGN
   - Same colours, same fonts, same layout, same images.
   - Only the broken parts were rebuilt.


IMPORTANT — ONE-TIME EMAIL ACTIVATION
--------------------------------------
The forms use FormSubmit.co — a free service that forwards form entries to
your email. You do not need an account or any API key.

The first time someone submits a form (you can do this yourself as a test),
FormSubmit will send a confirmation email to communitybuilder2024@gmail.com
asking you to ACTIVATE the email address. Just click the link inside that
email ONE TIME.

After that, every booking from the appointment form and every message from
the contact form will arrive in your inbox automatically, with all the
details (name, email, phone, department, preferred date, time slot, message,
etc.) laid out in a clean table.

If you want to use a different email later, open index.html and contact.html
and replace this line:
    var TARGET_EMAIL = "communitybuilder2024@gmail.com";
with your new email address.


NOTES
-----
- Forms work when the site is opened from a web host (any host). When opened
  directly from your hard drive (file://), the form submission may be blocked
  by your browser's security rules — that's normal for any contact form.
- FormSubmit's free tier is more than enough for a typical clinic website.

Build & Develop by Besto Solutions
