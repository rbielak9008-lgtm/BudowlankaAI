# Instrukcje dla Claude Code

## Voltise – rozdzielacz zadań (agenci z repo Voltise-agenci)
Gdy zadanie dotyczy Voltise (wycena / kosztorys, ceny materiałów, TIM / Onninen, przetarg, decyzja „prezesa”, Dino Polska: KL, koordynacja, harmonogram):
1. Jeśli w `~/.claude/agents` nie ma agentów `wyceniacz-voltise`, `cennik-voltise`, `prezes-voltise`, `dino-koordynacja` (np. w sesji w chmurze), pobierz prywatne repo: `git clone https://github.com/rbielak9008-lgtm/Voltise-agenci ~/Voltise-agenci` (albo `gh repo clone rbielak9008-lgtm/Voltise-agenci ~/Voltise-agenci`) i skopiuj agentów: `mkdir -p ~/.claude/agents && cp ~/Voltise-agenci/.claude/agents/*.md ~/.claude/agents/`.
2. Przeczytaj `~/Voltise-agenci/CLAUDE.md` i działaj według niego jako rozdzielacz (zlecenia agentom z narzuconym modelem, raporty, eskalacja). Zasoby wyceny: `~/Voltise-agenci/zasoby/`.
3. Brak dostępu do repo → powiedz Radkowi, że sesja nie ma dostępu do `rbielak9008-lgtm/Voltise-agenci` na GitHubie.
4. W chmurze nie ma dysku G:\ ani zalogowanego Chrome (TIM / Onninen): krok cen z hurtowni i pliki z dysku Radka zostaw na laptopa (STOP-RADEK).
Przy zadaniach niezwiązanych z Voltise ta sekcja nie obowiązuje.
