---
title: "Özet"
source: content/A10-homological-algebra/06-group-cohomology/summary.md
source_hash: "0644094b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $H^n(G, A)$ ve $H_n(G, A)$, $A^G$ değişmezlerinin ve $A_G$ kodeğişmezlerinin türetilmiş funktörleridir (@def:grco-cohomology, @def:grco-homology). Bunlar $\operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, A)$ ve $\operatorname{Tor}_n^{\mathbb{Z}[G]}(\mathbb{Z}, A)$'dır. $\mathbb{Z}$'nin bir tek projektif çözülümü onları bütün $A$ için hesaplar.
- Bar çözülümü her grup için işler (@thm:grco-bar). Diferansiyeli @eq:grco-cochain olan $G^n \to A$ kozincirlerini verir.
- Devirli bir grubun kohomolojisinin periyodu $2$'dir; çift sayı olan derecelerde $A^G/NA$ vardır (@thm:grco-cyclic). Serbest bir grubun $1$'in üstündeki derecelerde kohomolojisi yoktur (@thm:grco-free).
- $H^1(G, A)$, $A$'nın $A \rtimes G$'deki tümleyenlerinin eşlenik sınıflarını sayar (@thm:grco-complements). $H^2(G, A)$, $A$'nın $G$ ile, etkisi verilen etki olan genişlemelerini sayar (@thm:grco-extensions).
- Sonlu bir $G$ için $\lvert G \rvert$ mertebesi, $n \geq 1$ iken $H^n(G, A)$'yı sıfırlar (@cor:grco-annihilate). Demek ki sonlu bir grup, mertebesi ve indeksi aralarında asal olan değişmeli bir normal alt grup üzerinde parçalanır ve tümleyenler eşleniktir (@thm:grco-schur-zassenhaus).
- $H^n(G, \operatorname{Coind}_H^GB) \cong H^n(H, B)$'dir (@thm:grco-shapiro). Sonlu indeksli bir alt grup için $\operatorname{cor} \circ \operatorname{res} = [G : H]$'dir (@thm:grco-cor-res). Demek ki bir sınıf, her asal için tek bir Sylow alt grubunda $0$ olduğunda $0$'dır (@cor:grco-sylow).
- Kup çarpımı $H^\ast(G, R)$'yi bir dereceli halka yapar (@prop:grco-cup-rules) ve $H^\ast(C_n, \mathbb{Z}) = \mathbb{Z}[t]/(nt)$'dir (@prop:grco-cyclic-ring).
- Bir profinit grubun kohomolojisi, sonlu bölüm grupları üzerinden kolimittir (@thm:grco-profinite).
- Sonlu bir Galois genişlemesi için $H^1(G, L^\times) = 0$ (@thm:grco-hilbert-90), $n \geq 1$ için $H^n(G, L) = 0$ (@thm:grco-additive) ve $H^2(G, L^\times) \cong \operatorname{Br}(L/k)$'dir (@thm:grco-brauer).

## Simgeler

| Simge | Anlamı | Kısım |
| --- | --- | --- |
| $I_G$ | $G$'nin grup halkasının genişletme ideali | @sec:grco-definition |
| $A^G$ | bir $A$ $G$-modülünün değişmezleri, $G$'nin sabit bıraktığı elemanlar | @sec:grco-definition |
| $A_G$ | bir $A$ $G$-modülünün kodeğişmezleri, $G$'nin her elemanı sabit bıraktığı en büyük bölüm modülü | @sec:grco-definition |
| $H^n(G, A)$ | bir grubun, değerleri bir modülde olan kohomolojisi | @sec:grco-definition |
| $H_n(G, A)$ | bir grubun, değerleri bir modülde olan homolojisi | @sec:grco-definition |
| $C^n(G, A)$ | $n$ dereceli kozincirlerin, yani $G^n$'den $A$'ya fonksiyonların grubu | @sec:grco-definition |
| $N$ | sonlu bir grubun norm elemanı, elemanlarının toplamı | @sec:grco-cyclic |
| $\operatorname{res}$ | bir grubun bir sınıfının bir alt gruba kısıtlaması | @sec:grco-subgroups |
| $\operatorname{Coind}_H^G B$ | $G$'nin bir $H$ alt grubu üzerindeki bir $B$ modülünden koindüklenmiş modül | @sec:grco-subgroups |
| $\operatorname{cor}$ | sonlu indeksli bir alt gruptan gruba kokısıtlama | @sec:grco-subgroups |
| $x \cup y$ | iki kozincirin ya da sınıfın kup çarpımı | @sec:grco-cup |
| $\operatorname{Br}(L/k)$ | $k$'nin, $L$'nin parçaladığı Brauer sınıflarının grubu | @sec:grco-brauer |
