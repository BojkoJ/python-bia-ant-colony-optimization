# BIA – Cvičení 8 (Biologicky inspirované algoritmy)

Tento repozitář obsahuje řešení 8. cvičení z předmětu Biologicky inspirované algoritmy.
Cílem je implementace algoritmu Ant Colony Optimization na Travelling Salesman Problému.

https://michaelmachu.eu/data/pdf/bia/Exercise8.pdf

## Obsah

- `ant_colony_optimization_tsp.ipynb` – kompletní implementace ACO algoritmu v Jupyter notebooku:
  - **Ant Colony Optimization** pro TSP
  - Detailní komentáře a vysvětlení každé části algoritmu
  - Vizualizace počáteční a optimalizované trasy
  - Graf konvergence algoritmu
  - Analýza feromonové matice

## Jak spustit notebook

```powershell
# Spuštění Jupyter notebooku
jupyter notebook ant_colony_optimization_tsp.ipynb
```

## Ant Colony Optimization (ACO) – stručně

- **Ant Colony Optimization** (ACO) – bio-inspirovaný algoritmus založený na chování skutečných mravenců hledajících potravu
- Mravenci komunikují nepřímo pomocí **feromonů** (chemických látek), které zanechávají na svých cestách
- Klíčový princip: **Stigmergie** = nepřímá komunikace přes prostředí

### Jak ACO funguje:

1. **Inicializace feromonů**: Všechny hrany (cesty mezi městy) dostanou malé počáteční množství feromonu
2. **Konstrukce tras**: Každý mravenec konstruuje trasu pravděpodobnostně:
   - Pravděpodobnost výběru hrany závisí na:
     - **Množství feromonu** (kolektivní zkušenost)
     - **Viditelnosti** = 1/vzdálenost (lokální heuristika)
   - Vzorec: $P_{ij} = \frac{[\tau_{ij}]^\alpha \cdot [\eta_{ij}]^\beta}{\sum_{k} [\tau_{ik}]^\alpha \cdot [\eta_{ik}]^\beta}$
3. **Vypařování feromonů**: Všechny feromony se sníží o faktor (1-ρ)
   - Zabraňuje zaseknutí v lokálním optimu
   - Umožňuje zapomínání starých špatných informací
4. **Ukládání feromonů**: Každý mravenec přidá feromon na hrany své trasy
   - **Kratší trasy dostávají více feromonu!** (Δτ = Q/L)
   - Pozitivní zpětná vazba → dobré trasy jsou posilovány
5. **Opakování**: Proces se opakuje, feromony se koncentrují na nejlepších trasách

### Klíčové vlastnosti:

- **Pravděpodobnostní konstrukce** řešení (ne deterministická)
- **Kolektivní inteligence** - řešení vzniká interakcí mnoha agentů
- **Balance explorace/exploitace** - parametry α, β, ρ
- **Adaptivní učení** - algoritmus se učí z předchozích řešení

## Parametry ACO

- **n_ants** (20) – Počet mravenců v kolonii
  - Více mravenců → více diverzity, ale pomalejší
- **n_iterations** (200) – Počet iterací algoritmu
- **alpha** (1.0) – Váha feromonu (τ)
  - Vyšší α → silnější vliv feromonů → více exploitace
- **beta** (2.0) – Váha heuristiky/viditelnosti (η = 1/vzdálenost)
  - Vyšší β → preferuje kratší hrany → greedy chování
- **rho** (0.5) – Míra vypařování feromonu (0-1)
  - Vyšší ρ → rychlejší vypařování → více explorace
  - Nižší ρ → pomalejší zapomínání → více exploitace
- **Q** (100) – Konstanta pro množství ukládaného feromonu
  - Určuje sílu zpětné vazby

## Dataset

- **20 evropských měst** s náhodnými 2D souřadnicemi (0-1000 km)
- Města: Praha, Bratislava, Berlin, Budapest, Moscow, Ankara, Vienna, Warsaw, Rome, Athens, Paris, London, Madrid, Amsterdam, Brussels, Stockholm, Oslo, Copenhagen, Helsinki, Lisbon
- Používá se stejný seed (42) jako v GA pro srovnatelnost výsledků

## Vizualizace

Notebook obsahuje:

1. **Počáteční trasa** (červená) - nejhorší náhodné řešení
2. **Optimalizovaná trasa** (zelená) - nejlepší řešení nalezené ACO
3. **Graf konvergence** - průběh nejlepší vzdálenosti v čase
4. **Heatmapa feromonové matice** - vizualizace feromonů na hranách

## Poznámky

- Implementace je detailně okomentovaná v češtině pro vzdělávací účely
- Notebook obsahuje vysvětlení každé části algoritmu včetně matematických vzorců
- ACO je vhodný zejména pro kombinatorické optimalizační problémy (TSP, VRP, scheduling)
- Pro reprodukovatelnost je nastaven seed = 42
