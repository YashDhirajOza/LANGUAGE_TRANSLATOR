# Desktop language translator in Python

My first desktop app, from September 2023: type a text, choose two languages, press the button.

It uses Tkinter for the window and `googletrans` for the translation, so it knows more than 100 languages and needs the internet.

```bash
pip install googletrans==4.0.0rc1
python main.py
```

Keep `background.png` next to `main.py`. The program loads it at start. `googletrans` is an unofficial library, so it can stop when Google changes something.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
