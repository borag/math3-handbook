---
title: Özet
source: content/D11-olympiad-combinatorics/04-extremal/summary.md
source_hash: "3b6ad21e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- [[extremal-principle|Ekstremal ilke]] üç adımdan oluşur: bir nicelik seçin, bu niceliği en büyük ya da en küçük yapan bir nesnenin var olduğunu kontrol edin ve bu nesnenin istediğimiz özelliğe sahip olduğunu gösterin (@def:xtr-extremal-principle). Boş olmayan sonlu bir gerçek sayı kümesinin her zaman bir en büyük ve bir en küçük elemanı vardır. Boş olmayan bir doğal sayı kümesinin ise bir en küçük elemanı vardır. Sonsuz bir gerçek sayı kümesinin ikisi de olmayabilir.
- En uzun bir yolun ucunun bütün komşuları yolun üzerindedir (@lem:xtr-end). Bu yüzden $\delta(G) = d \ge 2$ olan bir çizgenin uzunluğu en az $d + 1$ olan bir döngüsü vardır (@prop:xtr-long-cycle).
- En yakın nokta çifti, pasta savaşı için bir tümevarım verir (@ex:xtr-pie). En küçük $d(P, \ell)$ uzaklığına sahip bir nokta ve bir doğru, Sylvester-Gallai teoreminin Kelly ispatını verir: hepsi tek bir doğru üzerinde olmayan sonlu sayıda noktanın sıradan bir doğrusu vardır (@thm:xtr-sylvester-gallai).
- En küçük bir karşı örnek, daha küçük bir karşı örnek verecekse var olamaz. Bu bir kural olarak işletilince sonsuz iniş olur. IMO 1988, Problem 6'da $(a, b) \mapsto (kb - a, b)$ atlaması, içinde 0 olan bir çifte ulaşılana kadar $a + b$ değerini küçültür, bu yüzden $k$ bir karedir (@prop:xtr-imo1988).
- Bir niceliği en küçük yapan bir düzen, bir kusurun her onarımı niceliği küçültüyorsa kusursuzdur. İki listenin elemanları ters sırada olduğunda çarpımların toplamı en küçüktür (@ex:xtr-rearrange). Toplam uzunluğu en küçük olan bir eşlemede kesişme yoktur (@prop:xtr-noncrossing). Uzunluk bir monovaryant olduğu için kesişme giderme süreci durur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d(P, \ell)$ | bir $P$ noktasının bir doğruya uzaklığı, yani $P$'nin doğrunun noktalarına olan en küçük uzaklığı | @sec:xtr-geometry |
