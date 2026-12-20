---
title: Hazır mısınız?
source: content/F7-type-theory/00-front/02-f7-are-you-ready.md
source_hash: "171669ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F2 Mantık ve F4 Biçimsel Matematik ciltlerinden kullandığı becerileri denetler. 15 soru içerir. İlk dokuz soruyu kalemle ve bilgisayar kullanmadan yapın. 10 ile 15 arasındaki sorularda cevaplarınızı yazdıktan sonra kontrol etmek için Lean kullanabilirsiniz. Çoğu kişi için yaklaşık 45 dakika gerekir. Cevaplar kitabın sonunda, @sec:f7-answers içinde yer alır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yanlış yaptıysanız, bu kitapta o beceriye ihtiyaç duyan bölüme gelmeden önce cevabın belirttiği kısmı okuyun. 1 ile 5 arasındaki sorular Bölüm 2'den itibaren gereklidir. 6 ile 8 arasındaki sorular Bölüm 3 ve 7 için gereklidir. 9. soru Bölüm 6 ve 13 için gereklidir. 10 ile 15 arasındaki sorular Bölüm 7 ile 12 arası için gereklidir.

## Doğal çıkarım

1. $(p \to q) \to ((q \to r) \to (p \to r))$ için bir doğal çıkarım türetimi verin. Her varsayımı hangi adımın kapattığını söyleyin.
2. RAA kullanmayan, $\neg \neg (p \vee \neg p)$ için bir türetim verin.
3. F2, $0 < \frac{1}{2} < 1$ üç değerinin bir tablosunu vermişti: $a \le b$ ise $a \to b = 1$, $a > b$ ise $a \to b = b$. $p$ değeri $\frac{1}{2}$ ve $q$ değeri $0$ iken Peirce yasası $((p \to q) \to p) \to p$ ifadesinin değerini hesaplayın. Sonuç neyi gösterir?
4. F2'nin Hilbert sistemi için çıkarım teoremini ifade edin.
5. $\varphi$, yalnızca $\to$ ile önerme değişkenlerinden kurulmuş bir formül olsun. $c(\varphi)$, $\varphi$ içindeki $\to$ sembollerinin sayısı ve $v(\varphi)$ değişkenlerin bulunuş sayısı olsun. Formüller üzerinde tümevarımla $v(\varphi) = c(\varphi) + 1$ olduğunu ispatlayın.

## Birinci mertebeden mantık

6. $\exists y \, R(x, y)$ formülünde hangi değişkenler serbest, hangileri bağlıdır? $y$ terimi bu formülde $x$ yerine konabilir mi? $x$ yerine dikkat etmeden $y$ koyarsak ne yanlış gider?
7. Bir öğrenci, ${\forall}\mathrm{I}$ kuralıyla açık $P(x)$ varsayımından $\forall x \, P(x)$ sonucunu türetiyor. Bu adım hangi koşulu bozuyor? Adımın sağlam olmadığını gösteren bir yapı verin.
8. RAA kullanmayan, $\exists x \, P(x) \to \neg \forall x \, \neg P(x)$ için bir türetim verin.
9. Gödel'in ikinci eksiklik teoremini F2'deki biçimiyle ifade edin.

## Lean

10. `fun (n : ℕ) => n + 1` ve `fun (α : Type) (a : α) => a` terimlerinin tiplerini verin. İkinci terimin tipi hangi evrendedir?
11. `Prop`, `Type` ve `Type 1` ifadelerini `Sort u` biçiminde yazın. Lean'de neden `Type : Type` yoktur?
12. `p q : Prop` olmak üzere, `p ∧ q → q ∧ p` tipinde bir terim yazın; taktik ispatı değil, terim yazın.
13. `Nat.rec` özyineleyicisi, `f 0 = z` ve `f (n + 1) = s n (f n)` koşullarını sağlayan bir `f : ℕ → ℕ` fonksiyonu verir. `z = 5` ve `s n r = r + 2` alın. `f 3` değerini hesaplayın ve `f n` için bir formül verin.
14. `n : ℕ` bir değişken olsun. `2 + 2 = 4`, `n + 0 = n` ve `0 + n = n` denklemlerinden hangilerini Lean `rfl` ile ispatlar? Bunlardan biri neden başarısız olur?
15. Lean'in üç standart aksiyomunu söyleyin. `#print axioms` bir teorem için neyi gösterir? `Classical.em` ispatı üç aksiyomdan hangisini kullanır?
