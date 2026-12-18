# GitHub profile makeover — implementation checklist

## Part 1 — Profile identity

1. Open https://github.com/settings/profile
2. Set your display name to `Anshul Bhuria`.
3. Set your bio to:
   `AI/ML-focused Computer Science student | Python | Machine Learning | Deep Learning | Computer Vision | Generative AI`
4. Add LinkedIn and a professional email if you are comfortable making them public.
5. Consider replacing the fictional-character avatar with a clear professional photo.
6. Do not claim a job title or expertise level you cannot support. “AI/ML-focused Computer Science student” is accurate positioning while you build experience.

## Part 2 — Create the special profile repository

1. Open https://github.com/new
2. Repository name: `anshul-197106` (exactly your username).
3. Set it to **Public**.
4. Add a README.
5. Create the repository.
6. Replace its `README.md` with the contents of `PROFILE_README.md`.
7. Replace every `ADD_*` placeholder with a real URL or detail. Remove any line you cannot verify.
8. Commit the change.

## Part 3 — Improve project repositories

For each project you want recruiters to see:

1. Confirm the code runs and remove secrets, API keys and personal data.
2. Add a clear one-line repository description.
3. Add 4–6 relevant topics from `REPOSITORY_METADATA.md`.
4. Improve `README.md` using `PROJECT_README_TEMPLATE.md`.
5. Add real screenshots under `docs/` and link them from the README.
6. Add `requirements.txt` or equivalent dependency instructions.
7. Document dataset source, license, verified size and limitations.
8. Publish actual evaluation metrics only. Do not invent accuracy.
9. Add a license only after choosing one that fits the project and its dependencies.

## Part 4 — Pin repositories

1. Open your profile.
2. Find **Pinned** / **Customize your pins**.
3. Select up to six repositories.
4. Suggested order: PlantHealthAI, Dreaddit Research, Mental Health Monitoring, RakshaNet, AI Hospital Management (if public and presentable), CourtBook.
5. Pin only repositories that have meaningful code and a useful README. If a project is unfinished, label it as a prototype or work in progress.

## Part 5 — Final quality check

- [ ] Profile README repository is public and named exactly `anshul-197106`.
- [ ] All profile links work.
- [ ] No placeholder text remains.
- [ ] No passwords, tokens, `.env` files or private datasets are committed.
- [ ] Project instructions work on a clean environment.
- [ ] Screenshots are genuine and current.
- [ ] Results identify the correct validation/test split.
- [ ] Pinned projects represent the work you can explain in an interview.
- [ ] Repository descriptions and topics are relevant and accurate.

## Useful official documentation

- Profile README: https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme
- Pin repositories: https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/pinning-items-to-your-profile
- Repository topics: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics
