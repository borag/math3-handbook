---
title: Hazır mısınız?
source: content/F5-computability/00-front/02-f5-are-you-ready.md
source_hash: "23179200"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F1 İspatlar ve F2 Mantık kitaplarından kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle çözün, bilgisayar kullanmayın. Çoğu kişi için yaklaşık 45 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:f5-answers içinde yer alır ve her cevap, beceriyi öğreten kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yanlış yaptıysanız, bu kitapta o beceriyi isteyen bölüme geçmeden önce cevabın belirttiği kısmı okuyun. 1 ile 5 arasındaki sorular Bölüm 1'den itibaren gerekir. 6 ve 7. sorular Bölüm 1 ve 14 için gerekir. 8 ile 10 arasındaki sorular Bölüm 7 ile 9 arası için gerekir. 11 ile 15 arasındaki sorular Bölüm 9, 10 ve 13 için, 12 ve 13. sorular ayrıca Bölüm 1 ve 3 için gerekir.

## Tümevarım, özyineleme ve sayma

1. Her $n \ge 1$ için $1 + 2 + \cdots + n = \frac{n(n + 1)}{2}$ olduğunu tümevarımla ispatlayın.
2. $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonunu $f(0) = 1$ ve $f(n + 1) = 2f(n) + 1$ ile tanımlayın. $f(0), \ldots, f(4)$ değerlerini hesaplayın, $f(n)$ için kapalı bir biçim tahmin edin ve bunu ispatlayın.
3. Cantor eşlemesi $\pi(m, n) = T(m + n) + n$ biçimindedir ve burada $T(d) = \frac{d(d + 1)}{2}$ olur. $\pi(2, 3)$ değerini hesaplayın. $\pi(m, n) = 12$ olan $(m, n)$ ikilisini bulun.
4. Sıfırlardan ve birlerden oluşan sonsuz dizilerin kümesinin sayılamaz olduğunu gösterin.
5. $\{a, b\}$ alfabesi üzerindeki sonlu dizgilerin kümesinin sayılabilir olduğunu gösterin.

## Önermeler mantığı

6. $(p \to q) \wedge (q \to p)$ önermesinin doğruluk tablosunu yazın. Hangi atamalar için doğrudur?
7. $(p \wedge q) \to r$ önermesini konjonktif normal biçimde yazın. $\{p \vee q, \ \neg p, \ \neg q\}$ tümce kümesi sağlanabilir mi?

## Birinci mertebeden mantık

8. Tek bir ikili bağıntı sembolü $R$ olan dilde, $R$'nin en büyük elemanı olmayan bir kesin doğrusal sıralama olduğunu söyleyen bir cümle yazın. Bu cümlenin modeli olan bir yapı ve modeli olmayan bir kesin doğrusal sıralama verin.
9. Gödel'in tamlık teoremini ifade edin. Bir makinenin $T$ teorisinin aksiyomlarını listeleyebildiğini varsayın. O zaman makine, $T \models \sigma$ olan $\sigma$ cümlelerini neden listeleyebilir?
10. Bir programa formüllerden oluşan sonlu bir ağaç veriliyor ve programın bu ağacın doğru bir türetim olup olmadığına karar vermesi gerekiyor. Program her düğümde neyi denetlemelidir ve neden her zaman durur?

## Aritmetik ve kodlama

11. Robinson aritmetiğinin $x + 0 = x$ ve $x + S(y) = S(x + y)$ aksiyomlarını kullanarak $\mathsf{Q}$ içinde $\bar{2} + \bar{2} = \bar{4}$ olduğunu ispatlayın. Burada $\bar{n}$, $n$ tane $S$ sembolü içeren $S(S(\cdots S(0)))$ sayı terimidir.
12. $\exists z < S(y) \; (x \cdot z = y)$ formülü sınırlı mıdır? $\mathbb{N}$ içinde $x$ ve $y$ hakkında ne söyler? $\exists y \, (y + y = x)$ formülü sınırlı mıdır ve $\mathbb{N}$ içinde sınırlı bir formüle denk midir?
13. F2'deki Gödel numaralamasında $\bot$, $\neg$ ve $\wedge$ sembollerinin numaraları 1, 2 ve 3'tür ve $s_1 \cdots s_k$ dizgisinin numarası $p_1^{\# s_1 + 1} \cdots p_k^{\# s_k + 1}$ olur. Burada $p_i$, $i$'inci asal sayıdır. Numarası $5400$ olan dizgi hangisidir? Bu bir formül müdür?
14. Gödel'in $\beta$ fonksiyonu $(c, d, i)$ üçlüsünü $c$'nin $1 + (i + 1)d$'ye bölümünden kalan sayıya götürür. $\beta(c, d, 0) = 1$ ve $\beta(c, d, 1) = 2$ olacak şekilde $c$ ve $d$ bulun.
15. Gödel'in birinci eksiklik teoremini F2'deki biçimiyle ifade edin. “Karar verilebilir bir aksiyom kümesi” hipotezi ne ister ve neden atılamaz?
