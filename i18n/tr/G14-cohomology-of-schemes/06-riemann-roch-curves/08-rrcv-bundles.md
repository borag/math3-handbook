---
title: "Bir eğri üzerinde vektör demetleri"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/08-rrcv-bundles.md
source_hash: "93416678"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğru demetlerine indirgeme

$\mathbb{P}^1$ üzerinde her vektör demeti doğru demetlerinin bir toplamıdır (@thm:cpsp-splitting). Başka eğriler üzerinde bu yanlıştır. Ama her vektör demetinin, doğru demetleriyle bir filtrasyonu vardır.

::: proposition prop:rrcv-filtration (Doğru demetleriyle filtrasyon) {lean="none: left to a later pass"}
$C$, bir $k$ cismi üzerinde, düzenli bir tamlık şeması olan bir eğri ve $\mathcal{E}$, $C$ üzerinde rankı $r \geq 1$ olan yerel serbest bir demet olsun.

1. Bütün $\mathcal{E}_i/\mathcal{E}_{i-1}$'ler tersinir olacak biçimde $0 = \mathcal{E}_0 \subset \mathcal{E}_1 \subset \dots \subset \mathcal{E}_r = \mathcal{E}$ yerel serbest alt demetleri vardır.
2. $\deg\mathcal{E} = \deg(\det\mathcal{E})$'dir.
:::

::: proof

1. Büyük $m$ için $\mathcal{E}(m)$ demetinin sıfırdan farklı bir kesiti vardır (@thm:qcoh-serre). Bu, $\mathcal{O}_C(m)_\eta$'nın bir tabanının seçimi farkıyla, $\mathcal{E}_\eta$ jenerik sapının sıfırdan farklı bir $s$ elemanıdır. $\mathcal{E}_1 \subset \mathcal{E}$, $\eta$'daki filizi $K(C)s$ doğrusunda olan bütün kesitlerin alt demeti olsun. O zaman $\mathcal{E}/\mathcal{E}_1$ burulmasızdır, çünkü $\mathcal{E}_\eta/K(C)s$'nin bir alt demetidir. Kapalı noktalardaki yerel halkalar ayrık değerleme halkalarıdır ve bunların üzerinde sonlu üreteçli burulmasız modüller serbesttir. Demek ki $\mathcal{E}_1$ tersinirdir ve $\mathcal{E}/\mathcal{E}_1$, rankı $r - 1$ olan yerel serbest bir demettir. Tümevarım gereğince bir filtrasyonu vardır. $\mathcal{E}$'deki ters görüntüleri alın.
2. Derece toplamsaldır (@thm:rrcv-degree), determinantlar ise çarpımsaldır (@lem:smo-det). Demek ki iki taraf da $\sum_i\deg(\mathcal{E}_i/\mathcal{E}_{i-1})$'dir.
:::

$\mathcal{E}_1$ demeti, kesitin görüntüsünün *doygunlaştırmasıdır*. Burada kesit bir $\mathcal{O}_C(-m) \to \mathcal{E}$ dönüşümüdür. Sıfırları varsa bir vektör alt demeti değildir ve $\mathcal{E}_1$ daha büyüktür. Cinsi $g$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri için @thm:rrcv-riemann-roch teoreminin 1. maddesi artık şunu söyler:
$$ h^0(\mathcal{E}) - h^0(\mathcal{E}^\vee \otimes \Omega_C) = \deg(\det\mathcal{E}) + r(1 - g) . $$ {#eq:rrcv-bundles}

Filtrasyon $\mathcal{E}$'yi belirlemez. Neyin eksik olduğunu görmek için rank $2$'ye bakarız. Basamakları $\mathcal{L}$ ve $\mathcal{M}$ olan bir vektör demeti, $\mathcal{M}$'nin $\mathcal{L}$ ile bir genişlemesidir. $\mathcal{M}^\vee$ ile burgudan sonra $\mathcal{O}_C$'nin $\mathcal{L} \otimes \mathcal{M}^\vee$ ile bir genişlemesidir. Demek ki @prop:shfc-ext-one gereğince $H^1(C, \mathcal{L} \otimes \mathcal{M}^\vee)$'de bir sınıfı vardır.

## Parçalanmayan ilk vektör demeti

::: proposition prop:rrcv-elliptic-extension (Cinsi bir olan bir eğri üzerinde genişlemeler) {lean="none: Mathlib has no cohomology of coherent sheaves on a projective curve"}
$E$, bir $k$ cismi üzerinde, cinsi $1$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri olsun.

1. $0 \to \mathcal{O}_E \to \mathcal{F} \to \mathcal{O}_E \to 0$ genişlemelerinin denklik sınıfları, boyutu $1$ olan $H^1(E, \mathcal{O}_E)$ uzayını oluşturur. Parçalanmayan bütün genişlemelerdeki $\mathcal{F}$ demetleri izomorftur. Bu demet için $\mathcal{F}_2$ yazarız.
2. $\deg\mathcal{F}_2 = 0$ ve $h^0(\mathcal{F}_2) = h^1(\mathcal{F}_2) = 1$'dir.
3. $\mathcal{L} \subset \mathcal{F}_2$ tersinir bir alt demet olsun. O zaman $\deg\mathcal{L} \leq 0$'dır ve derece yalnızca genişlemenin $\mathcal{O}_E$ alt demeti için $0$'dır. Demek ki $\mathcal{F}_2$, iki tersinir demetin bir direkt toplamı değildir.
:::

::: proof

1. Birinci iddia @prop:shfc-ext-one önermesi ve $h^1(\mathcal{O}_E) = 1$'dir. $0 \to \mathcal{O}_E \xrightarrow{i} \mathcal{F} \xrightarrow{q} \mathcal{O}_E \to 0$'ın sınıfı $c$ ve $\lambda \in k^\times$ olsun. Aynı $\mathcal{F}$ ve $i$ ile $\lambda^{-1}q$ dönüşümleriyle yazılan dizi tamdır. $q$'nun $\lambda$'ya gönderdiği bir yerel kesiti $\lambda^{-1}q$, $1$'e gönderir. Demek ki bu genişlemenin sınıfı $\lambda c$'dir. $\dim_k H^1(E, \mathcal{O}_E) = 1$ olduğundan sıfırdan farklı her sınıf, bir $c \neq 0$ için $\lambda c$ biçimindedir.
2. Derece toplamsaldır. Uzun tam dizi $0 \to k \to H^0(\mathcal{F}_2) \to k \xrightarrow{\delta} H^1(\mathcal{O}_E)$ ile başlar ve $\delta(1) = c \neq 0$'dır. Demek ki $h^0(\mathcal{F}_2) = 1$ ve $\chi(\mathcal{F}_2) = 0$'dır.
3. $q$, $\mathcal{L}$ üzerinde $0$ ise $\mathcal{L} \subseteq i(\mathcal{O}_E)$'dir. Demek ki $\deg\mathcal{L} \leq 0$'dır ve eşitlik yalnızca $\mathcal{L} = i(\mathcal{O}_E)$ için geçerlidir ($\mathcal{L}^\vee$ için @cor:rrcv-sections). $q$, $\mathcal{L}$ üzerinde $0$ değilse $\mathcal{L}^\vee$'nin sıfırdan farklı bir kesiti vardır. Demek ki $\deg\mathcal{L} \leq 0$'dır ve eşitlik durumunda $q : \mathcal{L} \to \mathcal{O}_E$ bir izomorfizmadır. O zaman dizi parçalanır ve bu yanlıştır. Demek ki derece negatiftir. Bir $\mathcal{L}_1 \oplus \mathcal{L}_2 = \mathcal{F}_2$ direkt toplamında derecelerin toplamı $0$'dır. Demek ki ikisi de $0$'dır ve iki toplanan da $i(\mathcal{O}_E)$'dir. Bu yanlıştır.
:::

Genişleme sınıflarının grubu bir doğrudur, ama üzerinde yalnızca iki vektör demeti vardır (@fig:rrcv-extensions). Bölüm demetinin bir otomorfizması sınıfı hareket ettirir ve vektör demetini korur.

::: figure fig:rrcv-extensions {fig=g14-rrcv-extensions width=0.9}
$\mathcal{O}_E$'nin $\mathcal{O}_E$ ile genişleme sınıflarının doğrusu. $0$ noktası direkt toplamdır. Öteki bütün noktalar farklı genişlemelerdir ve vektör demetleri aynıdır.
:::

::: example ex:rrcv-two-bundles (Derecesi 0 olan üç vektör demeti)
$P$, $E$ üzerinde bir rasyonel nokta olsun. $\mathcal{O}_E \oplus \mathcal{O}_E$, $\mathcal{F}_2$ ve $\mathcal{O}_E(P) \oplus \mathcal{O}_E(-P)$ vektör demetlerinin üçünün de rankı $2$, determinantı $\mathcal{O}_E$'dir. $h^0$ sayıları $2$, $1$ ve $1$'dir. Üçüncünün derecesi $1$ olan bir alt demeti vardır, $\mathcal{F}_2$'nin ise yoktur. $\mathbb{P}^1$ üzerinde $\operatorname{Ext}^1(\mathcal{O}, \mathcal{O}) = H^1(\mathcal{O})$ grubu $0$'dır, dolayısıyla $\mathcal{F}_2$ gibi bir vektör demeti yoktur.
:::

Derecenin ranka oranı, yani *eğim*, üç vektör demeti için de $0$'dır. Sıfırdan farklı hiçbir alt demetinin eğimi kendisininkinden büyük olmayan bir vektör demetine *yarı kararlı* denir. İlk ikisi yarı kararlıdır, üçüncüsü değildir. Bütün genişlemelerin ailesinde vektör demeti $0$ sınıfında $\mathcal{F}_2$'den $\mathcal{O}_E \oplus \mathcal{O}_E$'ye sıçrar. Demek ki ayrılmış bir uzayın noktaları, vektör demetlerinin bütün izomorfizma sınıfları olamaz. Bu yüzden G23 yarı kararlı vektör demetleriyle sınırlanır ve $\mathcal{F}_2$ ile $\mathcal{O}_E \oplus \mathcal{O}_E$ gibi iki vektör demetini özdeşleştirir.

::: check chk:rrcv-bundles

1. $C$, cinsi $g$ olan pürüzsüz ve geometrik olarak bağlantılı bir eğri olsun. Rankı $r$ olan $\mathcal{E}$ için $\chi(\mathcal{E}^\vee \otimes \mathcal{E})$'yi bulun.
2. $P$, $E$'nin bir rasyonel noktası olsun. $h^0(\mathcal{F}_2(P))$ ve $h^0(\mathcal{F}_2(-P))$'yi bulun.
3. @prop:rrcv-filtration önermesinin ispatının hangi adımı, düğümü olan bir eğri üzerinde bozulur?
:::
