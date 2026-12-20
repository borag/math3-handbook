---
title: Özet
source: content/A4-rings/11-noetherian-rings/summary.md
source_hash: "66bfa0d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir modül, $N_1 \subseteq N_2 \subseteq \cdots$ biçimindeki her alt modül zinciri duruyorsa artan zincir koşulunu sağlar. Bu koşul ancak ve ancak her alt modül sonlu üreteçli ise geçerlidir; yine ancak ve ancak alt modüllerin boş olmayan her kümesinin bir maksimal elemanı varsa geçerlidir (@thm:noeth-equivalent). Noether halkası, ideallerinde bu özelliği taşıyan bir halkadır. Cisimler ve PID'ler Noether halkasıdır (@prop:noeth-pid), $\mathbb{Z}[x_1, x_2, \dots]$ ise değildir (@ex:noeth-infinitely-many).
- Bir $N$ alt modülüne sahip $M$ modülü ancak ve ancak $N$ ve $M/N$ Noether modülü ise Noether modülüdür (@prop:noeth-module-extension). Bu yüzden Noether halkası üzerinde sonlu üreteçli bir modül Noether modülüdür (@prop:noeth-fg-module) ve bir Noether halkasının bölüm halkası da Noether halkasıdır (@prop:noeth-quotient). Bir Noether halkasının alt halkası Noether halkası olmak zorunda değildir.
- Hilbert taban teoremi: $R$ bir Noether halkasıysa $R[x]$ de öyledir (@thm:noeth-hilbert-basis). İspat, baş katsayıların $L_d(I)$ ideallerinden oluşan artan zinciri kullanır. Böylece $F[x_1, \dots, x_n]$, $\mathbb{Z}[x_1, \dots, x_n]$ ve bunlar üzerindeki her sonlu üreteçli cebir Noether halkasıdır (@cor:noeth-polynomials).
- Bir tek terimli ideal, bir polinomu ancak ve ancak onun her terimini içeriyorsa içerir (@lem:noeth-monomial-membership). Dickson lemması: her tek terimli ideal sonlu sayıda tek terimli ile üretilir ve $\mathbb{N}^n$ içindeki her sonsuz dizide $i < j$ olmak üzere $\alpha(i) \leq \alpha(j)$ koşulunu sağlayan iki terim vardır (@thm:noeth-dickson). Minimal üreteçler, merdivenin köşeleridir. Merdivenin altındaki standart tek terimliler, bölüm uzayının bir tabanını oluşturur (@prop:noeth-standard-basis).
- Baş tek terimliler sözlük sırasıyla alındığında, Dickson lemması bir cisim üzerinde taban teoreminin ikinci bir ispatını verir (@prop:noeth-leading-terms). Bu, Gröbner tabanlarının başlangıcıdır.
- $V(S)$ afin varyetesi, bir $S$ polinom kümesinin ortak sıfırlarının kümesidir. Her varyete sonlu sayıda polinomun sıfır kümesidir, varyetelerin her azalan zinciri durur (@prop:noeth-varieties-stop) ve her varyete indirgenemez varyetelerin sonlu bir birleşimidir (@prop:noeth-components).
- Bir Noether tamlık bölgesinde sıfırdan farklı ve tersinir olmayan her eleman indirgenemez elemanların çarpımıdır (@prop:noeth-factorization-exists). Çarpanlamanın tekliği $\mathbb{Z}[\sqrt{-5}]$ örneğindeki gibi bozulabilir. Bir Noether halkasında her has ideal, Zorn lemması kullanılmadan bir maksimal ideal içinde yer alır (@prop:noeth-maximal-ideal).
- $Q \neq R$ olan bir ideale, $R/Q$ halkasının her sıfır böleni nilpotent ise primer ideal denir. Radikali bir asal idealdir (@prop:noeth-primary-radical). $\mathbb{Z}$ içinde primer idealler $(0)$ ve $(p^k)$ idealleridir (@prop:noeth-primary-z). Bir Noether halkasında her has ideal primer ideallerin sonlu bir kesişimidir (@thm:noeth-lasker-noether), ama ayrışım tek türlü olmak zorunda değildir: $(x^2, xy) = (x) \cap (x^2, y) = (x) \cap (x, y)^2$.
- Artin halkası, ideallerin azalan zincirlerinin durduğu bir halkadır. Sonlu halkalar ve $F[x]/(f)$ Artin halkasıdır (@prop:noeth-artinian-examples), $\mathbb{Z}$ değildir ve bir Artin tamlık bölgesi bir cisimdir (@prop:noeth-artinian-domain).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L_d(I)$ | $R[x]$ içindeki bir $I$ idealinde derecesi $d$ olan polinomların baş katsayılarının ve $0$'ın oluşturduğu ideal | @sec:noeth-hilbert |
| $V(S)$ | bir $S$ polinom kümesinin sıfır kümesi, bir afin varyete | @sec:noeth-varieties |
| $I(X)$ | $X$'in her noktasında sıfır olan polinomların ideali | @sec:noeth-varieties |
