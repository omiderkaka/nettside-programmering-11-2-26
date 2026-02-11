# nettside-programmering-11-2-26
.<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Create Level — Geometry Dash Fan Site</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header>
    <h1>Create Level</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="create.html">Create</a>
    </nav>
  </header>
  <main>
    <section>
      <h2>Level Editor (simple)</h2>
      <p>Click cells to toggle blocks. Save to add level to browser (saved locally).</p>
      <div id="editor">
        <div id="grid"></div>
      </div>
      <form id="saveForm">
        <input id="lvlName" placeholder="Level name" required />
        <input id="lvlAuthor" placeholder="Author" required />
        <select id="lvlDifficulty">
          <option>Easy</option>
          <option>Normal</option>
          <option>Hard</option>
          <option>Insane</option>
        </select>
        <button type="submit">Save Level</button>
      </form>
    </section>
  </main>
  <script>
    const rows = 8, cols = 24;
    const grid = document.getElementById('grid');
    grid.style.gridTemplateColumns = `repeat(${cols}, 20px)`;
    for(let r=0;r<rows;r++){
      for(let c=0;c<cols;c++){
        const cell = document.createElement('div');
        cell.className = 'cell';
        cell.dataset.r = r; cell.dataset.c = c;
        cell.addEventListener('click', ()=> cell.classList.toggle('filled'));
        grid.appendChild(cell);
      }
    }

    document.getElementById('saveForm').addEventListener('submit', e=>{
      e.preventDefault();
      const name = document.getElementById('lvlName').value.trim();
      const author = document.getElementById('lvlAuthor').value.trim();
      const difficulty = document.getElementById('lvlDifficulty').value;
      const cells = [];
      document.querySelectorAll('#grid .cell').forEach((c,i)=> cells.push(c.classList.contains('filled')?1:0));
      const created = JSON.parse(localStorage.getItem('createdLevels')||'[]');
      created.unshift({id:Date.now(),name,author,difficulty,layout:cells});
      localStorage.setItem('createdLevels',JSON.stringify(created));
      alert('Level saved locally. Go to Home to see it.');
    });
  </script>
</body>
</html>

