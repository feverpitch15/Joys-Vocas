# Joy's Vocabulary

Live site: https://feverpitch15.github.io/Joys-Vocas/

The home page links to the child practice page and parent reference page. GitHub Pages publishes from the `main` branch root, so the public site is updated at the same URL whenever changes are pushed to `main`.

## Weekly update workflow

1. **Worksheet Detection**: Check `nonfiction/IMG_*.{jpg,JPG,jpeg,JPEG}` for the latest vocabulary practice worksheet (Unit and 10 words).
2. **Text & Content Extraction**:
   - Extract 10 words, parts of speech, textbook definitions (Book meaning), worksheet fill-in-the-blank examples, and child-friendly Korean explanations (Parent tips).
3. **5×2 Sprite Sheet Illustration Generation**:
   - Generate a 16:9 landscape 5×2 grid (10 panels) illustration sheet matching the 10 words in order (Top: 1~5, Bottom: 6~10).
   - Style: Clean 2D storybook style, no text/labels, equal rectangular panels.
   - Save/replace at `nonfiction/images/Gemini_Generated_Image_ubono3ubono3ubon.png`.
4. **Update Vocabulary Pages**:
   - `nonfiction/tuesday_word_cards_child.html`: Update Unit number and the `words` array (10 items).
   - `nonfiction/tuesday_word_cards.html`: Update Unit number and the 10 card details.
5. **Privacy & Deployment**:
   - Ensure source worksheet photos are excluded by `.gitignore`.
   - Push to `main`; GitHub Pages redeploys automatically to https://feverpitch15.github.io/Joys-Vocas/.

Worksheet photos named `IMG_*.JPG`, `IMG_*.jpg`, or `IMG_*.jpeg` directly inside `nonfiction` are excluded by `.gitignore`. Do not force-add them. The site and repository are public; only publish the vocabulary pages and generated illustrations, not source worksheet photos or personal information.


## Archived Vocabulary Pool (113 Words Total)
- **Unit 3-11**: tusk, unfortunate, pick, native, root, crack, nibble, illegal, rescue, under arrest
- **Unit 4-1**: superb, paradise, muscle, zany, fancy, scrub, tropical, gobble, invent, obey
- **Unit 4-2**: fantastic, fairy, tale, tiny, actually, peculiar, feathery, drag, lucky, sail
- **Unit 4-3**: cocoon, shell, huge, aboard, mostly, ability, tense, realize, enough, sparkly
- **Nov Week 2 (Test Week 3)**: respond, shipwreck, confess, lately, circus, mystery, crash, regular, clatter, jerk
- **Review Test (10 Words)**: paradise, scrub, gobble, invent, tiny, peculiar, lucky, sail, shell, ability
- **Week 3 (Test Week 4)**: head for, simple, preen, company, slowpoke, navigate, useful, charming, ancient, the early days
- **Unit 4-5**: shaped, simple, centimeter, tube, vitamin, mall, wear, fury, empty, villain
- **Review Test (10 Words)**: worth, lagoon, envy, crash, shipwreck, clatter, circus, navigate, preen, ancient
- **Unit 4-6**: rusty, accurate, deadly, gasp, nocturnal, hide, wisdom, nephew, chase, real
- **Week 5 (Test Week 6)**: take a look, brave, greedy, believe, radish, hurt, decide, liar, attach, interest
- **Unit 4-7**: thin, gross, wild, liver, toad, rainforest, shrub, creek, sorts, promise
- **Unit 4-8**: in tears, tough, sturdy, sickly, hut, improve, furious, delicate, heap, voice
- **Review Test (10 Words)**: simple, centimeter, tube, wear, villain, wisdom, gross, shrub, creek, promise
- **Week 7 (Test Week 8)**: starry, image, group, local, complete, waste, guilty, clear, health, tricky
- **Review Test (2 Sets, 20 Words)** — **Section A**: huge, paradise, simple, obey, wisdom, cocoon, mall, fantastic, chase, toad / **Section B**: scrub, hide, creek, tube, tale, villain, promise, invent, sparkly, sail
- **Friday Review Test (10 Words)**: hurt, liar, attach, in tears, furious, heap, group, waste, complete, tricky
- **Unit 4-10**: canary, pitch, evolve, perfectly, fin, stocky, blubber, risk, fuel, pirate
- **Review Test (20 Words)**: believe, brave, circus, coast, crash, furious, greedy, hut, improve, jerk, luck, navigate, pitch, preen, radish, siren, spark, sturdy, tricky, waste
- **Unit 4-11**: fresh, compare, blood, rattle, frozen, echo, alone, apex, chain, reach
