---
title: Özet
source: content/F14-monoidal-categories/03-string-diagrams/summary.md
source_hash: "8b66f310"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir monoidal imzanın harfleri ve kutuları vardır; her kutunun bir kaynak sözcüğü ve bir hedef sözcüğü vardır (@def:strd-signature). Bir ip diyagramı, birbirine uyan $(u, f, v)$ katmanlarının sonlu bir dizisidir (@def:strd-diagram).
- Yer değiştirme hamlesi, kutulardan biri öbürünün sağında durduğunda komşu iki katmanın yerlerini değiştirir ve buna sözcükler karar verir (@def:strd-interchange). Hamle, kaynağı ya da hedefi boş olan kutuları da kapsar.
- Hamle farkıyla diyagramlar, imza üzerindeki serbest katı monoidal kategoridir (@thm:strd-free).
- Her monoidal kategoride, kaynaktaki ve hedefteki parantezlerin her seçimi için bir diyagramın tam olarak bir değeri vardır (@thm:strd-value).
- Resimler arasındaki eşitlikler her monoidal kategoride doğrudur (@cor:strd-sound) ve hamle, hepsinde geçerli olan bütün eşitlikleri bulur (@cor:strd-complete).
- İlerleyen bir düzlem çizgesinin değeri bir deformasyon altında değişmez (@thm:strd-joyal-street, yalnızca ifade).
- Kutular ve eşitlikler bir katı monoidal kategoriyi belirler (@prop:strd-presentation). Bir skaler her kutunun ötesine geçer, ama her ipin ötesine geçmez.
- Bir diyagramın sınıfı sonludur, dolayısıyla eşitliğe karar verilebilir (@prop:strd-decidable). $() \to b$'nin üstündeki $a \to ()$ için sınıfta 3 diyagram vardır.
- Funktörler için bölgeler kategorilerdir. Bir eşleniklik, çekilerek düzleştirilebilen bükülmüş bir ip çiftidir (@prop:strd-adjunction) ve onun monad yasaları bir hamle ile iki zikzaktır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Sigma$ | harfleri $S$ ve kutuları $B$ olan bir monoidal imza | @sec:strd-diagrams |
| $s(f)$, $t(f)$ | bir $f$ kutusunun kaynağı ve hedefi | @sec:strd-diagrams |
| $(u, f, v)$ | kutusu $f$, solundaki sözcük $u$ ve sağındaki sözcük $v$ olan katman | @sec:strd-diagrams |
| $x \cdot d \cdot y$ | solunda $x$'in ipleri, sağında $y$'nin ipleri bulunan $d$ diyagramı | @sec:strd-diagrams |
| $d \sim e$ | $d$ ve $e$ arasındaki fark sonlu sayıda yer değiştirme hamlesidir | @sec:strd-interchange |
| $\mathcal{D}(\Sigma)$ | $\Sigma$ üzerindeki serbest katı monoidal kategori | @sec:strd-interchange |
| $X_a$, $X_f$ | bir $X$ atamasında $a$'nın nesnesi ve $f$'nin morfizması | @sec:strd-interchange |
| $d(X)$ | $d$ diyagramının bir $X$ ataması için değeri | @sec:strd-value |
| $d_{v, w}(X)$ | $d$'nin parantezli $v$ sözcüğünden $w$'ye değeri | @sec:strd-value |
| $\sim_R$ | aralarındaki fark hamleler ve $R$'deki eşitlikler olan diyagramların bağıntısı | @sec:strd-calculus |
| $\mathcal{D}(\Sigma \mid R)$ | $R$ eşitlikleriyle diyagramların katı monoidal kategorisi | @sec:strd-calculus |
