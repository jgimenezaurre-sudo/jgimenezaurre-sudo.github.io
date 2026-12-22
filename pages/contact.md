---
layout: page
title: Contact
permalink: /contact/
weight: 6
---

<div id="contact-form">
<h1>Let's work together!</h1>

<p><em>Send me a message with your project, your goals and the type of guidance or support you need. I will review it and get back to you with the next steps.</em></p>


<form action="https://formsubmit.co/jgimenezaurre@gmail.com" method="POST">

  <input type="hidden" name="_subject" value="New project enquiry - Javier Giménez Aurre">
  <input type="hidden" name="_template" value="table">
  <input type="hidden" name="_captcha" value="true">

  <input type="text" name="_honey" style="display:none">

  <div class="form-group">
    <label for="name">Name *</label>
    <input type="text" id="name" name="name" class="form-control" placeholder="Your name" required>
  </div>

  <div class="form-group">
    <label for="email">Email *</label>
    <input type="email" id="email" name="email" class="form-control" placeholder="Your email address" required>
  </div>

  <div class="form-group">
    <label for="company">Company name</label>
    <input type="text" id="company" name="company" class="form-control" placeholder="Your company (optional)">
  </div>

  <div class="form-group">
    <label for="phone">Phone number (including country code)</label>
    <input type="tel" id="phone" name="phone" class="form-control" placeholder="+34 600 000 000">
  </div>

  <div class="form-group">
    <label for="service">Which service are you interested in? *</label>
    <select id="service" name="service" class="form-control" required>
      <option value="" selected disabled>Select a service</option>

      <optgroup label="Service Packages">
        <option value="Custom REST API Development">Custom REST API Development</option>
        <option value="Systems and Application Integration">Systems and Application Integration</option>
        <option value="Enterprise Application Development">Enterprise Application Development</option>
        <option value="Software Maintenance and Evolution">Software Maintenance and Evolution</option>
        <option value="Technical Reinforcement for Development Teams">Technical Reinforcement for Development Teams</option>
      </optgroup>

      <optgroup label="Individual Services">
        <option value="REST Endpoint Development">REST Endpoint Development</option>
        <option value="Small REST API Development">Small REST API Development</option>
        <option value="Integration Between Two Applications">Integration Between Two Applications</option>
        <option value=".NET Bug Fixing">.NET Bug Fixing</option>
        <option value="Angular Feature Development">Angular Feature Development</option>
      </optgroup>

      <option value="Other / Not sure yet">Other / Not sure yet</option>
    </select>
  </div>

  <div class="form-group">
    <label for="message">Tell me about your project *</label>
    <textarea id="message" name="message" class="form-control" rows="6" placeholder="Describe your project, goals, requirements or technical needs..." required></textarea>
  </div>

  <p><small>* Required fields</small></p>

  <button type="submit" class="btn btn-primary">SEND MESSAGE</button>

</form>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const params = new URLSearchParams(window.location.search);
  const selectedService = params.get("service");
  const serviceField = document.getElementById("service");

  if (selectedService && serviceField) {
    const matchingOption = Array.from(serviceField.options).find(
      option => option.value === selectedService
    );

    if (matchingOption) {
      serviceField.value = selectedService;
    }
  }
});
</script>
