---
title: "Küçük salınımlar"
source: content/C8-classical-mechanics/04-small-oscillations/index.md
source_hash: "a91b0dfc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çift sarkacın iki topunu biraz bir yana çekip bırakın. Hareket genellikle düzensiz görünür, ama iki başlangıç özeldir. Alt çubuk, üst çubuğun $\sqrt2$ katı kadar ve aynı yana eğilirse, iki çubuk tek bir yavaş ritimle birlikte salınır. $\sqrt2$ katı kadar öbür yana eğilirse, daha hızlı tek bir ritimle birbirine karşı salınırlar. @fig:sosc-opening her iki deseni de gösterir. Her küçük hareket, bu ikisinin bir toplamına yakındır.

::: figure fig:sosc-opening {fig=c8-sosc-opening width=0.95}
Kütleleri ve çubukları eşit olan bir çift sarkacın durgun hâle yakın iki deseni; zaman birimi, $g/\ell = 1$ olacak biçimde seçilmiştir. Her resim, çubukların, yarım periyot boyunca zamanda eşit aralıklı yedi konumunu gösterir; açılar büyütülmüştür. (a) Yavaş desende iki çubuk da aynı yana eğilir. (b) Hızlı desende zıt yanlara eğilirler.
:::

Bu bölüm böyle desenleri, bir denge noktasının yakınındaki her sistem için açıklar. Önce bir sistemin ne zaman denge noktasının yakınında kaldığını buluruz. Sonra enerjinin yerine kuadratik kısmını koyarız ve doğrusal cebir bu kısmı, her serbestlik derecesi için bir tane olmak üzere, bağımsız osilatörlere ayırır. Onları sarkaçlar, bir kütle zinciri ve bir molekül için hesaplar, daha sert bir yayın ya da bir kısıtın onları nasıl değiştirdiğini sorarız. Son iki kısımda bir kuvvet ya da sistemin kendisindeki bir değişim sabit bir ritimle etki eder. İkinci tür, bir salıncağı hızlandırabilir ya da bir sarkacı baş aşağı tutabilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- doğal bir sistemin denge noktalarını bulmak ve kesin bir minimumda kararlılığı ispatlamak;
- bir denge noktasının yakınındaki doğrusal denklemleri iki simetrik matristen yazmak;
- normal modları ve frekansları hesaplamak ve bir sıfır modu tanımak;
- vuruları açıklamak ve periyotlarını bulmak;
- en düşük frekansı sınırlamak ve daha sert bir yayın ya da bir kısıtın frekansları nasıl kaydırdığını söylemek;
- periyodik bir kuvvete yanıtı, rezonansta ve rezonanstan uzakta, bulmak;
- periyodik katsayılı bir $q'' = -c(t)q$ denkleminin kararlılığına tek bir izden karar vermek.

## Ön koşullar

Bölüm 2'den [[natural-mechanical-system|doğal mekanik sistemler]] (@def:lagm-natural-system), hareket denklemleri (@eq:lagm-natural-equations) ve enerjileri (@thm:lagm-energy) gerekir. A1'den simetrik bir matrisin [[quadratic-form|kuadratik form]]u, [[positive-definite|pozitif tanımlı]] matrisler, [[cholesky-factorization|Cholesky ayrışımı]], spektral teorem (@thm:spectral-real) ve [[rayleigh-quotient|Rayleigh bölümü]] (@def:rayleigh-quotient) gerekir. N4'ten [[resonance|rezonans]] (@prop:lsys-resonance), bir denge noktasında [[linearization|doğrusallaştırma]] (@def:lzn-linearization), Lyapunov ve Chetaev teoremleri (@thm:lyap-stability, @thm:lyap-chetaev) ve [[hill-equation|Hill denklemi]] (@thm:lvar-hill) ile birlikte [[monodromy-matrix|monodromi matrisi]] (@def:lvar-monodromy) gerekir.
