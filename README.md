# 📖 Poeme Showcase

Un site artistic conectat la **Supabase**, care permite:

- Afișarea poemelor cu titlu, poet și text
- Upload pentru audio 🎤, imagine 🖼 și video 🎬
- Editarea poemelor existente

## 🚀 Deploy pe Netlify
1. Creează un cont pe [Netlify](https://app.netlify.com)
2. Conectează acest repo GitHub
3. Deploy automat (nu e nevoie de build command, doar publish directory: `./`)

## 🔑 Configurare Supabase
În fișierele `index.html`, `upload.html`, `edit.html` există deja setate cheile tale Supabase:

```js
const SUPABASE_URL = "https://qoyibnegsxsnxjoyjjfm.supabase.co";
const SUPABASE_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InFveWlibmVnc3hzbnhqb3lqamZtIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTcwNTkxODIsImV4cCI6MjA3MjYzNTE4Mn0.7wJOkq0LfRj7LKyB5_4Mkp-q0SobH4yygr7B46RnsPA";
```

Acestea conectează aplicația la baza ta de date Supabase.
