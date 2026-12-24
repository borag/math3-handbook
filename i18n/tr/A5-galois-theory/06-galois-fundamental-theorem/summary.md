---
title: Özet
source: content/A5-galois-theory/06-galois-fundamental-theorem/summary.md
source_hash: "18e8f3a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu bir genişlemenin Galois grubu $\operatorname{Gal}(L/K)$, onun $K$-otomorfizmalarının grubudur (@def:ftgt-galois-group). Ayrılabilir bir polinomun $\operatorname{Gal}(f)$ grubu, onun parçalanma cisminin grubudur ve kökler üzerinde sadık etki eder (@def:ftgt-poly-group). Bir indirgenemez çarpanın kökleri tek bir yörünge oluşturur. Bu yüzden $f$, ancak ve ancak etki geçişliyse indirgenemezdir ve bu durumda $\deg f$, $\lvert\operatorname{Gal}(f)\rvert$ sayısını böler (@prop:ftgt-transitive).
- Sürekli kullandığımız örnekler şunlardır: $\mathbb{Q}(\sqrt 2, \sqrt 3)$ için $V_4$, $\mathbb{Q}(\sqrt[3]{2}, \omega)$ için $S_3$, $\mathbb{F}_{p^n}/\mathbb{F}_p$ için $n$ mertebeli devirli grup ve $\mathbb{Q}(\zeta_7)$ için $(\mathbb{Z}/7)^\times$ (@ex:ftgt-four-groups).
- Bir otomorfizma grubu $H$ için sabit cisim $L^H$, her $h \in H$ elemanının sabit bıraktığı elemanların kümesidir (@def:ftgt-fixed-field). Bir grubun bir cisme giden farklı karakterleri doğrusal bağımsızdır (@thm:ftgt-dedekind). Sonlu bir $H$ grubu için $[L : L^H] = \lvert H\rvert$ ve $\operatorname{Gal}(L/L^H) = H$ olur (@thm:ftgt-artin).
- Normal ve ayrılabilir olan sonlu bir genişlemeye Galois genişlemesi denir (@def:ftgt-galois-extension). Bu koşul, $L$ ayrılabilir bir polinomun parçalanma cismi olmasına, $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ olmasına ve $\operatorname{Aut}(L/K)$ grubunun sabit cisminin $K$ olmasına denktir (@thm:ftgt-galois-equiv). $\alpha$ elemanının minimal polinomu, onun yörüngesi üzerinde $x - \sigma(\alpha)$ çarpanlarının çarpımıdır (@prop:ftgt-orbit-minpoly). Her $E$ ara cismi için $L/E$ bir Galois genişlemesidir (@prop:ftgt-galois-over-intermediate).
- Temel teorem: $L/K$, grubu $G$ olan sonlu bir Galois genişlemesi ise $H \mapsto L^H$ ve $E \mapsto \operatorname{Gal}(L/E)$ dönüşümleri, kapsamayı ters çeviren, birbirinin tersi olan birebir örten fonksiyonlardır. $[L : E] = \lvert\operatorname{Gal}(L/E)\rvert$ olur ve $[E : K]$ alt grubun indeksidir. $E/K$, ancak ve ancak $\operatorname{Gal}(L/E)$, $G$ içinde normalse bir Galois genişlemesidir ve bu durumda $\operatorname{Gal}(E/K) \cong G/\operatorname{Gal}(L/E)$ olur (@thm:ftgt-fundamental). Eşlenik cisimler eşlenik alt gruplara karşılık gelir (@prop:ftgt-conjugate-fields).
- $L^H$ cisminin bir üreteci, uygun bir $\alpha$ için bir yörünge toplamıdır, yani $h \in H$ üzerinde farklı $h(\alpha)$ değerlerinin toplamıdır. Bunun uygunluğu, minimal polinomunun derecesiyle test edilir (@alg:ftgt-fixed-generator). $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin beş ara cismi vardır (@prop:ftgt-v4). $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cisminin altı ara cismi vardır ve bunlardan $\mathbb{Q}(\omega)$, $\mathbb{Q}$ ile $L$ arasında kalıp ikisinden de farklı olan ve $\mathbb{Q}$ üzerinde Galois olan tek cisimdir (@prop:ftgt-s3).
- $x^4 - 2$ polinomunun parçalanma cisminin derecesi 8 ve grubu $D_4$'tür. Bu grup, köklerin oluşturduğu kare üzerinde etki eder. On alt grubu on cisim verir. Bunların arasında $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(i)$, $\mathbb{Q}(i\sqrt 2)$, $\mathbb{Q}(\sqrt[4]{2})$ ve $\mathbb{Q}((1 + i)\sqrt[4]{2})$ vardır (@prop:ftgt-d4).
- Sabit olmayan her karmaşık polinomun bir karmaşık kökü vardır (@thm:ftgt-fta). İspat bir Sylow 2-alt grubunu, derecesi tek sayı olan gerçek polinomların gerçek köklerini ve $\mathbb{C}$ içindeki karekökleri kullanır.
- Cebirsel bir $z \in \mathbb{C}$ sayısı, ancak ve ancak minimal polinomunun parçalanma cisminin derecesi 2'nin bir kuvvetiyse çizilebilirdir (@thm:ftgt-constructible-2group).
- $L/K$ bir Galois genişlemesi ve $F$ herhangi bir cisim ise $\operatorname{Gal}(LF/F) \cong \operatorname{Gal}(L/L \cap F)$ olur. $F/K$ de bir Galois genişlemesi ise $\operatorname{Gal}(LF/K)$ grubu, iki grubun çarpımına gömülür. Bu gömme ancak ve ancak $L \cap F = K$ ise örtendir (@prop:ftgt-compositum).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Gal}(.)$ | bir $L/K$ genişlemesinin Galois grubu ($\operatorname{Gal}(L/K)$ olarak) ya da ayrılabilir bir $f$ polinomunun Galois grubu ($\operatorname{Gal}(f)$ olarak) | @sec:ftgt-group |
| $L^{H}$ | bir $L$ cisminin otomorfizmalarından oluşan bir $H$ grubunun sabit cismi | @sec:ftgt-fixed |
