<!DOCTYPE html><html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SPACE NOTES</title>
  <style>
    body {
      font-family: sans-serif;
      background: #f8fafc;
      margin: 0;
      color: #111;
    }
    header {
      position: sticky;
      top: 0;
      background: rgba(255,255,255,0.9);
      backdrop-filter: blur(6px);
      border-bottom: 1px solid #ddd;
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    header h1 { margin: 0; font-size: 1.2rem; font-weight: bold; }
    main { max-width: 900px; margin: auto; padding: 16px; }
    .post-card {
      background: #fff;
      border-radius: 16px;
      box-shadow: 0 1px 4px rgba(0,0,0,0.1);
      overflow: hidden;
      margin-bottom: 20px;
      cursor: pointer;
    }
    .post-card img { width: 100%; height: 200px; object-fit: cover; }
    .post-card h3 { margin: 12px; font-size: 1.1rem; }
    .post-card p { margin: 0 12px 12px; color: #555; font-size: 0.9rem; }
    .tags span { background: #eef; padding: 2px 8px; border-radius: 12px; margin: 0 4px 4px 0; font-size: 0.8rem; display: inline-block; }
    .btn { background: #4f46e5; color: #fff; padding: 8px 14px; border: none; border-radius: 12px; cursor: pointer; font-size: 0.9rem; }
    .editor, .reader { background: #fff; border-radius: 16px; box-shadow: 0 1px 4px rgba(0,0,0,0.1); padding: 16px; margin-bottom: 20px; }
    textarea, input { width: 100%; padding: 8px; border-radius: 8px; border: 1px solid #ccc; margin-top: 6px; }
    footer { text-align: center; color: #777; font-size: 0.8rem; padding: 20px; }
  </style>
</head>
<body>
  <header>
    <h1>SPACE NOTES</h1>
    <button class="btn" onclick="openEditor()">สร้างบทความ</button>
  </header>  <main>
    <div id="postList"></div>
    <div id="postReader" style="display:none"></div>
    <div id="postEditor" style="display:none"></div>
  </main>  <footer>
    © <span id="year"></span> SPACE NOTES — ตัวอย่างเว็บไซต์บทความดาราศาสตร์
  </footer><script>
  const postListEl = document.getElementById('postList');
  const postReader = document.getElementById('postReader');
  const postEditor = document.getElementById('postEditor');

  function loadPosts(){
    return JSON.parse(localStorage.getItem('posts')||'[]');
  }
  function savePosts(posts){
    localStorage.setItem('posts', JSON.stringify(posts));
  }

  function renderList(){
    postListEl.style.display = 'block';
    postReader.style.display = 'none';
    postEditor.style.display = 'none';
    const posts = loadPosts();
    if(posts.length===0){
      postListEl.innerHTML = '<p style="color:#555">ยังไม่มีบทความ</p>';
      return;
    }
    postListEl.innerHTML = '';
    posts.forEach((p,i)=>{
      const card = document.createElement('div');
      card.className = 'post-card';
      card.onclick = ()=> openReader(i);
      card.innerHTML = `
        ${p.cover?`<img src="${p.cover}" alt="">`:''}
        <h3>${p.title}</h3>
        <p>${p.excerpt||''}</p>
        <div class="tags">${(p.tags||[]).map(t=>`<span>#${t}</span>`).join('')}</div>
      `;
      postListEl.appendChild(card);
    });
  }

  function openReader(index){
    const posts = loadPosts();
    const p = posts[index];
    postListEl.style.display = 'none';
    postReader.style.display = 'block';
    postEditor.style.display = 'none';
    postReader.innerHTML = `
      <div class="reader">
        <button onclick="renderList()">← กลับ</button>
        ${p.cover?`<img src="${p.cover}" style="width:100%;border-radius:16px;margin-top:12px">`:''}
        <h2>${p.title}</h2>
        <p style="color:#777;font-size:0.8rem">เผยแพร่: ${new Date(p.date).toLocaleString('th-TH')}</p>
        <div>${(p.content||'').replace(/\n/g,'<br>')}</div>
        <div style="margin-top:12px">
          <button class="btn" onclick="openEditor(${index})">แก้ไข</button>
          <button class="btn" style="background:#e11d48" onclick="deletePost(${index})">ลบ</button>
        </div>
      </div>`;
  }

  function openEditor(index){
    const posts = loadPosts();
    const p = index!=null? posts[index]: {title:'',excerpt:'',content:'',tags:[],cover:'',date:new Date().toISOString()};
    postListEl.style.display = 'none';
    postReader.style.display = 'none';
    postEditor.style.display = 'block';
    postEditor.innerHTML = `
      <div class="editor">
        <button onclick="renderList()">← ยกเลิก</button>
        <h3>${index!=null?'แก้ไขบทความ':'สร้างบทความ'}</h3>
        <label>หัวเรื่อง<input id="edTitle" value="${p.title}"></label>
        <label>คำโปรย<input id="edExcerpt" value="${p.excerpt}"></label>
        <label>แท็ก (คั่นด้วย ,)<input id="edTags" value="${(p.tags||[]).join(',')}"></label>
        <label>รูปปก (URL)<input id="edCover" value="${p.cover}"></label>
        <label>เนื้อหา<textarea id="edContent" rows="8">${p.content}</textarea></label><div style="margin-top:10px"><button class="btn" onclick="saveEditor(${index!=null?index:''})">บันทึก</button></div>
  </div>`;

}

function saveEditor(index){ const posts = loadPosts(); const newPost = { title: document.getElementById('edTitle').value, excerpt: document.getElementById('edExcerpt').value, tags: document.getElementById('edTags').value.split(',').map(x=>x.trim()).filter(Boolean), cover: document.getElementById('edCover').value, content: document.getElementById('edContent').value, date: new Date().toISOString() }; if(index!==undefined && index!==''){ posts[index]=newPost; }else{ posts.unshift(newPost); } savePosts(posts); renderList(); }

function deletePost(index){ if(confirm('ลบบทความนี้หรือไม่?')){ const posts = loadPosts(); posts.splice(index,1); savePosts(posts); renderList(); } }

document.getElementById('year').textContent = new Date().getFullYear(); renderList(); 
</script>
</body>
</html>