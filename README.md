Ex-09- Event Registration using Figma
Date: 11/12/2026
AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

CODE:
<!DOCTYPE html>
<html>
<head>
<title>TechFest 2026</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<style>
body{background:#f4f7ff}
.hero{background:#0b2a6b;color:white;padding:50px;text-align:center}
</style>
</head>
<body>

<div class="hero">
<h1>TechFest 2026</h1>
<p>Innovate • Create • Compete</p>
<p>March 15-16, 2026 | Main Auditorium</p>
<button class="btn btn-warning">Register Now</button>
</div>

<div class="container mt-4">
<div class="row text-center">
<div class="col-md-4"><div class="card p-3"><h4>Hackathon</h4><p>24 Hour Coding</p><b>₹50,000 Prize</b></div></div>
<div class="col-md-4"><div class="card p-3"><h4>Paper Presentation</h4><p>Research Ideas</p><b>₹20,000 Prize</b></div></div>
<div class="col-md-4"><div class="card p-3"><h4>Web Design</h4><p>UI/UX Contest</p><b>₹15,000 Prize</b></div></div>
</div>

<div class="card mt-4 p-4">
<h3 class="text-center">Event Registration</h3>
<input class="form-control mt-3" placeholder="Full Name">
<input class="form-control mt-3" placeholder="Email">
<input class="form-control mt-3" placeholder="College Name">
<select class="form-select mt-3">
<option>Select Event</option><option>Hackathon</option>
<option>Paper Presentation</option><option>Web Design</option>
</select>
<button class="btn btn-primary w-100 mt-3" onclick="alert('Registered Successfully!')">Register</button>
</div>
</div>

<footer class="bg-dark text-white text-center p-3 mt-4">
TechFest 2026 | Designed by Aishlyn
</footer>
</body>
</html>

OUTPUT:
<img width="1892" height="977" alt="Screenshot 2026-12-27 181826" src="https://github.com/user-attachments/assets/d37e93bb-b408-4edf-96b2-aac223b32c89" />


RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
