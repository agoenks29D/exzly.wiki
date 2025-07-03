Here are some common questions developers ask when using **Exzly**. If your question isn't answered here, feel free to [open an issue](https://github.com/agoenks29D/exzly/issues)!

---

- [🔧 General](#-general)
- [🧩 Feature Branches](#-feature-branches)
- [⚙️ Configuration](#️-configuration)
- [🧪 Testing](#-testing)
- [🚀 Deployment](#-deployment)
- [👥 Contributing](#-contributing)
- [🤖 Misc](#-misc)

## 🔧 General

**Question:** What is Exzly exactly?  
**Answer:** Exzly is a Node.js/Express.js boilerplate built with modular architecture. It provides built-in user management and a variety of optional features via Git-based branches.

**Question:** Can I use Exzly for a production application?  
**Answer:** Absolutely. Exzly is built with production in mind. Just make sure to configure your environment properly and test your merged features.

**Question:** Is Exzly a CMS or a framework?  
**Answer:** Neither. It's a _starter kit_ or _base project_ — you still have full control of the app logic, but you get user auth, structure, and optional features out-of-the-box.

---

## 🧩 Feature Branches

**Question:** How do I add a feature like blog or OAuth?  
**Answer:** Just fetch and merge the corresponding feature branch into your current working branch. See [Feature Branches](Feature-Branches) for detailed instructions.

**Question:** Can I combine multiple feature branches?  
**Answer:** Yes, but it's best to merge one at a time and resolve any conflicts along the way.

**Question:** Some feature branches are marked as Experimental or In Progress. Should I avoid them?  
**Answer:** Not necessarily. You can try them out, but we recommend reviewing the code and testing thoroughly before using them in production.

**Question:** What does "🔒 Premium" mean in the feature list?  
**Answer:** It means the branch is part of our premium module collection and is not available in the public repository. You can request access by contacting the maintainer.

---

## ⚙️ Configuration

**Question:** What's the difference between `.env.example` and `.env`?  
**Answer:** `.env.example` is a template. You need to copy it to `.env` and customize it to fit your environment.

**Question:** I added a feature branch, but something broke. What should I check?  
**Answer:**

1. Check if the feature introduced new `.env` variables
2. Run `npm install` if there are new dependencies
3. Review the README or comments inside the branch
4. Open an issue if you need help

**Question:** Can I enable HTTPS?  
**Answer:** Yes. Set `ENABLE_HTTPS=true` in your `.env` and provide the paths to your SSL key and cert files.

## 🧪 Testing

**Question:** How do I run the test suite?  
**Answer:**

```bash
npm test
```

**Question:** How do I generate test coverage reports?
**Answer:**

```bash
npm run test:cov
```

**Question:** What is tested by default?
**Answer:** Basic authentication and user management routes are covered. You’re encouraged to write your own tests as you add features.

## 🚀 Deployment

**Question:** Can I deploy Exzly to a VPS or cloud provider?
**Answer:** Yes! Exzly works on any platform that supports Node.js. You can use tools like PM2, Nginx, or Docker for deployment.

**Question:** Does Exzly support process management?
**Answer:** Yes, we recommend using PM2 for production. It handles auto-restart, logging, and process clustering.

**Question:** How do I build and serve static files?
**Answer:** Place your static assets in the `/public` directory. They’ll be served automatically via Express.

## 👥 Contributing

**Question:** Can I contribute a feature?
**Answer:** Of course! Fork the repo, create a feature branch, and open a pull request.

**Question:** I have a bug or idea. Where should I go?
**Answer:** You can [create a new issue](https://github.com/agoenks29D/exzly/issues) or start a discussion.

## 🤖 Misc

**Question:** Will you support TypeScript?
**Answer:** Maybe in the future! We’re currently focused on stability of the core architecture, but a TypeScript branch could be added later.

**Question:** Does Exzly have a frontend UI?
**Answer:** Not yet. Exzly currently focuses on backend architecture, but frontend integration is easy thanks to its clean routing structure.

**Question:** Can I use Exzly in an existing project?
**Answer:** It's possible, but Exzly is designed as a starter kit. It works best as the foundation for new applications.

Still got questions? 👉 [Open an issue](https://github.com/agoenks29D/exzly/issues) or join the discussion on GitHub!
