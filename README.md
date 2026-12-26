# Claude Anime Studio

Claude Code skills for writing and producing AI-generated anime and animated shorts — built while making real episodes and a contest entry, so they carry the mistakes we already paid for.

*Türkçe açıklama aşağıda.*

| Skill | What it does |
|---|---|
| **anime-sakuga-production** | Story → e-konte storyboard → character settei → keyframes → shots → sakuga moments → edit → score → review, on Higgsfield. Camera language, believable-motion rules, prompt structures, model routing, budget by shot difficulty, a contest checklist and a living lessons log. |
| **scriptwriter** | YouTube long-form, Shorts/Reels and narrative scripts (episodes, short films, AI animation). An idea gate (conflict, feeling, obstacle, ending), packaging and hooks, retention structure, want/need/flaw, scene and dialogue rules, A/V tables, shot-beat sheets, polish passes (including a Turkish filler-phrase list), true stories and real footage. |

The skills are knowledge and workflow only: no scripts, no API keys. Production steps assume the Higgsfield MCP connector, but the craft parts work with any video model.

## Install

**As a plugin (recommended)** — in Claude Code:

```
/plugin marketplace add EnginYuvaktas/claude-anime-studio
/plugin install anime-studio@claude-anime-studio
```

Restart Claude Code if the skills don't appear. They show up as `anime-studio:anime-sakuga-production` and `anime-studio:scriptwriter` and trigger on their own when you work on anime, animation or scripts.

**Or copy the folders** into your personal skills directory:

```bash
git clone https://github.com/EnginYuvaktas/claude-anime-studio.git
cp -r claude-anime-studio/plugins/anime-studio/skills/* ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/EnginYuvaktas/claude-anime-studio.git
Copy-Item -Recurse claude-anime-studio\plugins\anime-studio\skills\* $HOME\.claude\skills\
```

## Keep them yours

`anime-sakuga-production/references/lessons-log.md` is meant to grow: append every failed generation, surprise and working prompt, and promote repeated lessons into the golden rules. Models and prices change — re-check `references/higgsfield-models.md` before a production.

## Credits

Ideas were studied, rewritten and combined from: [makevoid/claude-make-an-anime](https://github.com/makevoid/claude-make-an-anime) (MIT), [alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle), [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill), [jawhnycooke/claude-code-anime-mj](https://github.com/jawhnycooke/claude-code-anime-mj), [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), [ailabs-393/ai-labs-claude-skills](https://github.com/ailabs-393/ai-labs-claude-skills), [TubeLab](https://tubelab.net/youtube-scriptwriter), [theneoai/awesome-skills](https://github.com/theneoai/awesome-skills) and [flickrz/film-skill](https://github.com/flickrz/film-skill). No code was copied. See `scriptwriter/references/sources.md` for what came from where.

---

## Türkçe

Yapay zekâ ile anime ve kısa animasyon yazmak ve üretmek için Claude Code skill'leri. Gerçek bölümler ve bir yarışma filmi üretirken oluşturuldu; yapılmış hataları tekrar yapmamak için dersleri içinde taşıyor.

- **anime-sakuga-production**: hikâyeden bitmiş anime kısa filme kadar Japon stüdyo akışı (e-konte, settei, keyframe, shot, sakuga anı, kurgu, müzik, inceleme), Higgsfield model seçimleri, bütçe ve hata günlüğü.
- **scriptwriter**: YouTube, Shorts ve anlatı (bölüm, kısa film, animasyon) senaryoları; fikir kapısı (çatışma, duygu, engel, final), kanca, izlenme süresi yapısı, karakter ve sahne kuralları, şablonlar, Türkçe doldurma ifadeleri listesi.

**Kurulum:** Claude Code'da yukarıdaki iki `/plugin` komutunu çalıştır ya da `skills` klasörlerini `~/.claude/skills/` içine kopyala.

## License

MIT
