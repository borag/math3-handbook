---
title: Hazır mısınız?
source: content/F2-logic/00-front/02-f2-are-you-ready.md
source_hash: "812c8547"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F1 İspatlar kitabından kullandığı becerileri yoklar. 15 soru içerir. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişi için yaklaşık 40 dakika yeter. Cevaplar kitabın sonunda, @sec:f2-answers içinde yer alır ve her cevap, becerinin öğretildiği F1 kısmını belirtir. Sorular F1'in gösterimini kullanır: “gerektirir” için $\Rightarrow$, doğruluk değerleri için D ve Y.

12 ya da daha fazla soruyu doğru yaparsanız Bölüm 1'den başlayın. Bir soruyu yanlış yaparsanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabın belirttiği kısmı okuyun. 1 ile 3 ve 7 ile 10 arasındaki sorulara Bölüm 1'den itibaren ihtiyaç vardır. 4 ile 6 arasındaki sorulara Bölüm 5 ve 6 için ihtiyaç vardır. 11. soruya Bölüm 2 ve 7 için, 12 ile 14 arasındaki sorulara Bölüm 4, 7, 8 ve 11 için, 15. soruya ise Bölüm 10 için ihtiyaç vardır.

## Önermeler

1. $((p \Rightarrow q) \wedge (q \Rightarrow r)) \Rightarrow (p \Rightarrow r)$ önermesinin doğruluk tablosunu yapın. Bu bir totoloji midir?
2. $p \Rightarrow q$ ile $\neg q \Rightarrow \neg p$ önermelerinin mantıksal olarak denk olduğunu, $p \Rightarrow q$ ile $q \Rightarrow p$ önermelerinin ise denk olmadığını gösterin. Sonra “$n^2$ çift ise $n$ çifttir” önermesinin karşıt tersini yazın.
3. Yalnızca $p$, $q$, $\neg$ ve $\wedge$ kullanan ve $p \vee q$ ile mantıksal olarak denk olan bir önerme yazın. Aynısını $p \Rightarrow q$ için yapın.

## Niceleyiciler

4. $\forall \varepsilon > 0 \; \exists \delta > 0 \; \forall x \; (|x| < \delta \Rightarrow |f(x)| < \varepsilon)$ önermesinin değillemesini yazın. $\neg$ işaretini, yalnızca bir yüklemin önünde duracak ya da hiç kalmayacak şekilde içeri taşıyın.
5. $\mathbb{N}$ tanım kümesinde, $\forall x \, \exists y \, (x < y)$ ve $\exists y \, \forall x \, (x < y)$ önermelerinden hangisi doğrudur? Her cevap için bir gerekçe verin ve niceleyicilerin sırasının neden önemli olduğunu söyleyin.
6. $P(x)$ ve $Q(y)$, en az bir nesnesi olan bir tanım kümesi üzerinde yüklemler olsun ve $S$, içinde $x$ bulunmayan bir önerme olsun. $(\exists x \, P(x)) \Rightarrow S$ ile $\forall x \, (P(x) \Rightarrow S)$ önermelerinin aynı doğruluk değerini aldığını gösterin. Sonra, bütün niceleyicileri başta olan prenex biçimde, $\exists x \, P(x) \Rightarrow \forall y \, Q(y)$ ile aynı doğruluk değerini alan bir önerme bulun.

## İspatlar

7. Her $n$ tam sayısı için $n^2 + n$ sayısının çift olduğunu durumlara ayırarak ispatlayın. Sonra en küçük pozitif rasyonel sayı olmadığını çelişkiyle ispatlayın.

## Tümevarım ve özyineleme

8. Her $n \ge 1$ için $1 + 2 + 4 + \dots + 2^{n-1} = 2^n - 1$ olduğunu tümevarımla ispatlayın.
9. $a_1 = 1$, $a_2 = 3$ olsun ve $n \ge 3$ için $a_n = a_{n-1} + 2a_{n-2}$ olsun. Her $n \ge 1$ için $a_n = (2^{n+1} + (-1)^n)/3$ olduğunu güçlü tümevarımla ispatlayın.
10. $f(0) = 1$ olsun ve her $n \in \mathbb{N}$ için $f(n + 1) = 2f(n) + 1$ olsun. $f(4)$ değerini hesaplayın ve her $n$ için $f(n) = 2^{n+1} - 1$ olduğunu ispatlayın. F1'in hangi teoremi, bu iki denklemin tek bir $f : \mathbb{N} \to \mathbb{N}$ fonksiyonunu tanımladığını söyler?

## Bağıntılar

11. $\mathbb{Z}$ üzerinde, 4 sayısı $a - b$ farkını bölüyorsa $a \sim b$ olsun. $\sim$ bağıntısının bir denklik bağıntısı olduğunu ispatlayın. $[a] \mapsto [a^2]$ kuralı, $\mathbb{Z}/{\sim}$ bölüm kümesinden kendisine iyi tanımlı bir fonksiyon mudur? $[a] \mapsto$ ($a$ sayısının 8'e bölümünden kalan) kuralı, $\mathbb{Z}/{\sim}$ bölüm kümesinden $\mathbb{N}$'ye iyi tanımlı bir fonksiyon mudur? Her cevap için bir gerekçe verin.

## Sayılabilir ve sayılamaz kümeler

12. Her $n \ge 1$ için $A_n = \{m/n : m \in \mathbb{Z}\}$ olsun. Her $A_n$ kümesinin sayılabilir olduğunu gösterin ve $\mathbb{Q}$ kümesinin sayılabilir olduğu sonucuna varın.
13. $\Sigma$ sayılabilir bir semboller kümesi olsun. $\Sigma$ içindeki sembollerden oluşan bütün sonlu dizgilerin kümesinin sayılabilir olduğunu ispatlayın. $p_0, p_1, p_2, \dots$ harflerinden, $\neg$, $\wedge$, $\vee$, $\Rightarrow$ ve parantezlerle kurulan önermelerin kümesinin sayılabilir olduğu sonucuna varın.
14. $\mathbb{N}$ kümesinden $\{0, 1\}$ kümesine giden bütün fonksiyonların kümesinin sayılamaz olduğunu ispatlayın. 13. soruyu kullanarak, sayılabilir bir $\Sigma$ kümesindeki sembollerden oluşan hiçbir sonlu dizginin betimlemediği bir doğal sayı kümesi olduğunu gösterin.

## Doğal sayılar

15. $E = \{0, 2, 4, \dots\}$ çift doğal sayıların kümesi olsun ve $z = 0$, $s(n) = n + 2$ olsun. $(E, z, s)$ bir Peano sistemi midir? Sonra $a$, doğal sayı olmayan bir nesne olsun, $P = \mathbb{N} \cup \{a\}$ ve $z = 0$ olsun; $n \in \mathbb{N}$ için $s(n) = n + 1$ ve $s(a) = a$ olsun. Bir Peano sisteminin üç koşulundan hangileri $(P, z, s)$ için sağlanır, hangileri sağlanmaz?
