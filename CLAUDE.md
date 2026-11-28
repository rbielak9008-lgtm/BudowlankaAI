# Instrukcje dla Claude Code

## Voltise – rozdzielacz zadań
Dotyczy zadań Voltise: wycena / kosztorys, ceny materiałów, TIM / Onninen, przetarg, decyzja „prezesa”, Dino Polska (KL, koordynacja, harmonogram).

**Na laptopie Radka i na VPS:** agenci `wyceniacz-voltise`, `cennik-voltise`, `prezes-voltise`, `dino-koordynacja` są podpięci globalnie, a rozdzielacz jest w `Voltise-agenci/CLAUDE.md` (laptop: `C:\Users\rbiel\Voltise-agenci`, VPS: `~/Voltise-agenci`). Przeczytaj go i działaj według niego.

**W sesji w chmurze na tym repo:** agentów Voltise tu nie ma, a prywatne repo `Voltise-agenci` nie jest dołączone do tej sesji. Nie próbuj go klonować ani dołączać. Zamiast tego:
1. Powiedz Radkowi wprost: pełny rozdzielacz z agentami działa w sesji w chmurze uruchomionej na repo `rbielak9008-lgtm/Voltise-agenci`, a najlepiej w stałej sesji „Voltise” na laptopie (dysk G:, zalogowany Chrome z TIM / Onninen).
2. Jeśli Radek chce działać tutaj: użyj skilli z konta claude.ai (`wycena-voltise`, `cennik-voltise`, `prezes-voltise`, `dino-koordynacja`) i zaznacz, że to starsze wersje bez rozdzielacza.
3. W chmurze nie ma dysku G:\ ani zalogowanego Chrome: krok cen z hurtowni i pliki z dysku Radka zostaw na laptopa (STOP-RADEK).

Przy zadaniach niezwiązanych z Voltise ta sekcja nie obowiązuje.
