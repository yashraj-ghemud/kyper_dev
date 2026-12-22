![A typed request becomes files on the left and a finished page on the right](.github/readme-assets/hero.svg)

# Kyper Dev

Describe an app in a sentence and watch an agent write the files.

- Files stream in live as they are written.
- Projects are saved, so you can come back and ask for changes.
- Rotates between OpenRouter keys when one runs out.

## Run it

```bash
npm install
copy .env.example .env
npm run db:push
npm run dev
```

## Good to know

- The agent is a separate service in `mini-services/agent-service`. Start that too.

---

Made by [Yashraj Ghemud](https://github.com/yashraj-ghemud).
