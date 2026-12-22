---
title: "Burnside'dan sonra"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/07-bpq-after.md
source_hash: "11e36a3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burnside teoremi 1904'te yayımladı [@burnside1904] ve kitabının ikinci baskısına koydu [@burnside1911]. İspatı, bu bölümün ispatı gibi, karakterleri kullanıyordu. Bu kısım, sonradan nelerin geldiğini ve teoremin neyi söylemediğini sıralar.

## Karakter kullanmayan ispatlar

Goldschmidt 1970'te, ikisi de tek sayı olan iki asal için grup teorisiyle bir ispat verdi [@goldschmidt1970]. Bender 1972'de bütün asal ikilileri için bir ispat verdi [@bender1972]. Matsuyama 1973'te $2$ asalını ele aldı [@matsuyama1973] ve bu, Goldschmidt'in makalesiyle birlikte, karakter kullanmayan ikinci bir ispat verir. Bu ispatlar, mertebesi $p^aq^b$ olan ve çözülebilir olmayan en küçük bir grupla çalışır ve onun alt gruplarını ayrıntılı olarak inceler. Bu bölümün karakterlerle verdiği ispat daha kısadır.

## Tek sayı olan mertebeler

Burnside'ın ötesindeki en büyük adım Feit ve Thompson'ın teoremidir [@feitthompson1963]: mertebesi tek sayı olan her grup çözülebilirdir (A3, @thm:solv-feit-thompson). İspatı $250$ sayfadan uzundur ve karakterler araçlarından biridir. @lem:solv-simple ile birlikte bu teorem, değişmeli olmayan her basit grubun mertebesinin çift sayı olduğunu söyler.

## Teoremin söylemediği

Karşıtı doğru değildir. $C_{30}$ devirli grubu çözülebilirdir ve mertebesinin üç asal çarpanı vardır. Mertebesi $p^aq^b$ olan bir grubun normal bir Sylow alt grubu da olmayabilir: $S_4$'ün mertebesi $2^3 \cdot 3$'tür ve ne Sylow $2$-alt grupları ne de Sylow $3$-alt grupları normaldir. Demek ki teorem çözülebilirliği verir, normal alt gruplar için bir reçete vermez. Küçük $pq$ ve $p^2q$ durumlarında grup teorisi daha fazlasını verir. @exr:bpq-pq mertebesi $pq$ olan grupları karakterlerle ele alır; A3, @cor:solv-pq ise bunların çözülebilirliğini Sylow alt gruplarıyla ispatlar.
