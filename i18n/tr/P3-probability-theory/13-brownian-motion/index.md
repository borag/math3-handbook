---
title: Brown hareketine ilk bakış
source: content/P3-probability-theory/13-brownian-motion/index.md
source_hash: "86d8a6cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hileli olmayan bir madenî parayı $n$ kez atın ve $S_k$, $k$ atıştan sonra tura sayısından yazı sayısını çıkarınca bulunan sayı olsun. Zamanı $n$ kat, uzayı $\sqrt{n}$ kat küçültün: ölçeklenmiş yürüyüş $0 \le t \le 1$ için $W_n(t) = S_{\lfloor nt \rfloor} / \sqrt{n}$ olur. Go fonksiyonu `RescaledWalk`, her $n$ için tohum $9$ ile bu türden $100\,000$ yürüyüş çalıştırır.

| $n$ | $\operatorname{Cov}\big(W_n(\frac12), W_n(1)\big)$ | $\mathbb{P}\big(\max_{t \le 1} W_n(t) \ge 1\big)$ |
| --- | --- | --- |
| $10$ | $0.4993$ | $0.2254$ |
| $100$ | $0.4998$ | $0.3175$ |
| $1000$ | $0.5014$ | $0.3115$ |

Kovaryans her $n$ için $\frac12$'dir, çünkü $\operatorname{Cov}(S_j, S_k) = \min(j, k)$. Yürüyüşün $1$ yüksekliğine ulaşma olasılığı $0.3173$'e yaklaşır, ama yavaş ve düzensiz biçimde. Yürüyüş $\lceil \sqrt{n} \rceil$ kafes noktasına ulaşmalıdır. Bu sayı $n = 10$ için $4 > 3.16$, $n = 1000$ için $32 > 31.6$'dır ve bu iki değeri aşağı çeker. $n = 100$ için düzey tam olarak $10$'dur. @thm:brown-walk-reflection ile bulunan kesin değerler $0.2266$, $0.3197$ ve $0.3118$'dir. Tablo bunlardan rastgele hata kadar ayrılır. @fig:brown-opening her $n$ için bir yürüyüş çizer.

::: figure fig:brown-opening {fig=p3-brown-opening width=1.0 panels=3}
$[0, 1]$ üzerinde $W_n(t) = S_{\lfloor nt \rfloor} / \sqrt{n}$ biçiminde ölçeklenmiş üç basit rastgele yürüyüş, numpy tohumu $1$ ile. (a) $n = 10$ için adımlar açıkça görünür. (b) $n = 100$ için yol ince bir zikzaktır. (c) $n = 10\,000$ için hiçbir adım görünmez ve yol pürüzlü, sürekli bir eğriye benzer.
:::

Bu pürüzlü eğri, rastgele bir sürekli fonksiyon olarak var mıdır? Dağılımını hangi sayılar belirler ve limit neden $0.3173 = 2\big(1 - \Phi(1)\big)$ olur? Bu bölüm bu soruları yanıtlar. Brown hareketini $\min(s, t)$ kovaryansıyla tanımlar, Lévy yöntemiyle kurar ve yollarının karesel değişiminin $t$ olduğunu ve hiçbir noktada türevinin olmadığını ispatlar. Sonra Bölüm 10 ve 11'in martingalleri çıkış olasılıklarını, yansıma ilkesi de maksimumunun dağılımını verir.

Go örnekleri, Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu belirtir. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerininkinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ölçeklenmiş rastgele yürüyüşlerin sonlu boyutlu dağılımlarının limitlerini bulmak ve bir Gauss sürecini ortalaması ve kovaryansıyla tanımlamak;
- Brown hareketini kovaryansıyla ya da artımlarıyla tanımlamak ve Schauder fonksiyonlarıyla Lévy inşasıyla kurmak;
- Brown hareketinin ölçeklemesini, kaydırmasını ve zaman terslemesini kovaryanslar üzerinde kontrol etmek ve $B_t / t \to 0$ olduğunu ispatlamak;
- yolların karesel değişiminin $t$, değişiminin sınırsız olduğunu ve hiçbir noktada türevinin olmadığını ispatlamak;
- çıkış olasılıklarını ve ortalama çıkış zamanlarını bulmak için $B_t$, $B_t^2 - t$ ve $e^{\theta B_t - \theta^2 t / 2}$ martingallerini kullanmak;
- bir yürüyüşün maksimumunun dağılımını yansıma ilkesiyle bulmak ve Brown yollarını bilinen bir yanlılıkla simüle etmek.

## Ön koşullar

P1'den normal dağılımı (Bölüm 6), basit rastgele yürüyüşü ve kumarbazın iflasını (Bölüm 12) ve Borel ve Cantelli'nin birinci lemmasını (Bölüm 2) bilmeniz gerekir. D1'den kafes yolları için yansıma ilkesini (Bölüm 3) bilmeniz gerekir. N3'ten düzgün yakınsaklığı ve M-testini (Bölüm 7) ve Weierstrass fonksiyonunu (Bölüm 9) bilmeniz gerekir. N6'dan π-λ teoremini (Bölüm 2), monoton ve baskın yakınsaklık teoremlerini (Bölüm 6) ve Tonelli teoremini (Bölüm 7) bilmeniz gerekir. Bu ciltten Kolmogorov genişleme teoremini (Bölüm 3), güçlü yasayı (Bölüm 4), sürekli dönüşüm teoremini ve Prokhorov teoremini (Bölüm 5), Cramér-Wold yöntemini (Bölüm 6) ve Gauss vektörlerini (Bölüm 7) bilmeniz gerekir. Ayrıca koşullu beklenen değeri (Bölüm 9), isteğe bağlı durdurmayı ve Doob eşitsizliklerini (Bölüm 10), martingal yakınsaklığını (Bölüm 11) ve kanonik zinciri (Bölüm 12) bilmeniz gerekir.
