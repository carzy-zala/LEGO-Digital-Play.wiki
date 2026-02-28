<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Data Sources</h1>
<p>This pipeline uses two publicly available, free datasets. Both are downloaded automatically on first run.</p>
<hr>
<h2>Source 1 — LDraw</h2>
<p><strong>URL:</strong> https://library.ldraw.org<br>
<strong>Download:</strong> https://library.ldraw.org/library/updates/complete.zip<br>
<strong>Size:</strong> ~170MB (zip), ~400MB extracted<br>
<strong>License:</strong> CC BY 4.0</p>
<h3>What It Is</h3>
<p>LDraw is a community-maintained open standard for LEGO CAD programs. It contains 3D geometry files for every official LEGO part ever produced — over 10,000 parts in total.</p>
<h3>File Format — <code>.dat</code></h3>
<p>Every LEGO part is a plain text <code>.dat</code> file. Each line is a command:</p>

Line Type | What It Is | Example
-- | -- | --
0 | Comment / metadata | 0 Brick 2 x 4
1 | Sub-part reference | 1 16 0 0 0 1 0 0 0 1 0 0 0 1 stud.dat
2 | Line (2 vertices) | 2 24 -40 24 -20 40 24 -20
3 | Triangle (3 vertices) | 3 16 -20 24 -40 -20 0 -40 20 0 -40
4 | Quad face (4 vertices) | 4 16 -40 0 -20 -40 24 -20 40 24 -20 40 0 -20
5 | Optional line | 5 24 -40 24 -20 40 24 -20 ...


<p>To add more parts, update <code>PARTS_TO_PROCESS</code> in <code>config.py</code>. The pipeline will automatically download and process them on the next run.</p></body></html><!--EndFragment-->
</body>
</html>