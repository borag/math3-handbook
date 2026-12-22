---
title: "Bir çağrı merkezi"
source: content/P4-stochastic-processes/06-chains-queues/01-ctq-opening.md
source_hash: "f43094da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir destek hattına çağrılar, hızı saatte $\lambda = 40$ olan bir [[poisson-process|Poisson süreci]] olarak gelir. Üç temsilci bunları geliş sırasına göre yanıtlar ve bütün temsilciler meşgulken bir arayan bekler. Hizmet süreleri bağımsızdır ve ortalaması $3$ dakika olan üstel dağılıma sahiptir, dolayısıyla tek bir temsilci saatte $\mu = 20$ hızıyla hizmet verir. Bir arayanın ne sıklıkta beklediğini soruyoruz.

Çağrılar bir saatte $40 \cdot 3 = 120$ dakikalık iş getirir ve temsilcilerin $180$ dakikası vardır. Demek ki her temsilci zamanın $\frac23$'ünde meşguldür. Hızlı bir tahmin, temsilcileri bağımsız üç madenî para gibi ele alır ve hepsinin meşgul olma olasılığı için $(\frac23)^3 = \frac{8}{27} \approx 0.30$ verir.

Bir simülasyon başka bir şey söyler. Go fonksiyonu `CallCentre`, hiç arayan yokken başlayan on saatlik bir günü $1$ tohumuyla çalıştırır. Bu günde $415$ çağrı oldu ve arayanların $170$'i bekledi; bu, $0.410$ oranıdır. En uzun bekleme $6.3$ dakikaydı.

$2$ tohumuyla simüle edilmiş $2000$ günün ortadaki $\%90$'ında oran $0.319$ ile $0.556$ arasındaydı. $1.5$ milyon dakika süren ve yaklaşık bir milyon çağrı içeren bir çalıştırma, $3$ tohumuyla $0.4441$ verdi. Demek ki $0.30$ tahmini yanlıştır. Temsilciler bağımsız değildir: biri meşgulken, son zamanlarda çok çağrı gelmiş olması daha olasıdır.

$X_t$, $t$ anındaki arayanların sayısı olsun. $X_t = k$ iken bir sonraki çağrı $\operatorname{Exp}(\lambda)$ dağılımlı bir süre sonra gelir ve süren $\min(k, 3)$ hizmetten ilk biteni $\operatorname{Exp}(\mu \min(k, 3))$ dağılımlı bir süre sonra biter. [[memoryless|Belleksizlik özelliği]] gereğince geçmişle ilgili başka hiçbir şeyin önemi yoktur. Demek ki $X$, $\{0, 1, 2, \ldots\}$ sonsuz kümesi üzerinde, hızları yalnızca duruma bağlı olan sürekli zamanlı bir Markov zinciridir. $0.444$ oranını bulmak için üç şeye ihtiyacımız var: böyle bir zincirin iyi tanımlı olması, bir durağan dağılımının olması ve uzun vadeli oranların bu dağılımla uyuşması.

Kopenhag telefon şirketi için çalışan A. K. Erlang, 1909'da çağrıların bir santrale nasıl geldiğini sordu [@erlang1909]. Bekleme olasılığı için onun adını taşıyan formül @prop:ctq-erlang-c önermesidir.

::: check chk:ctq-opening
1. Ortalama kaç temsilci meşguldür ve sıra sonsuza kadar büyümediği sürece cevap neden temsilcilerin sayısına bağlı değildir?
2. Çağrılar bir an için durur ve iki arayan hizmet almaktadır. Bunlardan birinin işi bitene kadar geçen sürenin dağılımı nedir?
3. Dördüncü bir temsilci katıldığında $X$'in hızlarında ne değişir?
:::
