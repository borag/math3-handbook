---
title: Özet
source: content/D11-olympiad-combinatorics/11-construction-proofs/summary.md
source_hash: "74865d32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- En büyük ya da en küçük değeri soran bir problem, bir sınıra ve bu sınıra ulaşan bir örneğe ihtiyaç duyar. $n$ barışçıl kale için her zaman bulunan en büyük boş karenin kenarı $\lfloor \sqrt{n - 1} \rfloor$'dir (@prop:cons-rooks). Sütun blokları sınırı verir, $m$ tabanında bir satır numarasının iki basamağının yerini değiştirmek de örneği verir.
- Tümevarım, bir nesneyi daha küçük bir nesneden kurar. Yansıtma, $G_d$'yi $G_{d+1}$'e çevirir: komşularının yalnızca bir yerde farklı olduğu bütün ikili kelimelerin bir listesi (@prop:cons-gray). $D_k$ de Bruijn çizgesindeki bir Euler devresi, uzunluğu $k$ olan her kelimeyi bir kez gösteren, uzunluğu $2^k$ olan döngüsel bir dizi verir (@lem:cons-directed-euler, @thm:cons-de-bruijn).
- Açgözlü bir kural, her adımda en iyi parçayı alır. Birim kesirlerde işlem her zaman farklı paydalarla biter (@prop:cons-egyptian), madenî paralarda başarısız olabilir, çizgelerde ise $n/(\Delta + 1)$ köşeli bir bağımsız küme verir (@ex:cons-independent).
- Bir algoritma, çıktısının var olduğunun ispatıdır. Üç ve dört kutu üzerindeki hamle döngüleri madenî paraları ikiye katlar ve 2'lerden kuleler kurar. Bu yolla IMO 2010'da $2010^{2010^{2010}}$ madenî paraya ulaşılır (@lem:cons-double, @lem:cons-tower, @prop:cons-boxes). İki kutu arasındaki bir değişim, çevresindeki kartların kutularını da belirler ve IMO 2000'de 12 yerleştirme kalır (@lem:cons-change, @prop:cons-magician).
- En zor problemlerde örnek, sınırın kesin olması gereken yeri gösterir. IMO 2023'te $2^t$ ile $2^{t+1} - 1$ arasındaki satır grupları için birer kırmızı daire, satırların toplamlarından gelen $\lfloor \log_2 n \rfloor + 1$ sınırına ulaşır (@lem:cons-ninja-sum, @prop:cons-japanese). IMO 2018'de Amy yerlerin yarısını kullanır, Eren dört yerlik döngüler içinde cevap verir ve ikisi de 100 verir (@prop:cons-stones).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G_d$ | uzunluğu $d$ olan ikili yansıtılmış Gray kodu | @sec:cons-induction |
