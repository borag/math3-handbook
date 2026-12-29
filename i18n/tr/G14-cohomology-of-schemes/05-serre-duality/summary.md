---
title: "Özet"
source: content/G14-cohomology-of-schemes/05-serre-duality/summary.md
source_hash: "80421aac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Ext}^i(\mathcal{F}, \mathcal{G})$ bir gruptur, $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$ ise bir demettir. Koherent demetler için bu demetin sapları, yerel halkalar üzerindeki $\operatorname{Ext}$ modülleridir (@cor:sdua-ext-coherent). Yerelden globale spektral dizi ikisini birleştirir (@thm:sdua-local-global) ve büyük bir burgudan sonra yalnızca global kesitler önemlidir (@prop:sdua-ext-twist).
- $P = \mathbb{P}^n_k$ üzerinde her $\mathcal{F}$ koherent demeti için $\operatorname{Ext}^i(\mathcal{F}, \omega_P)$ uzayı $H^{n-i}(P, \mathcal{F})$'nin dualidir (@thm:sdua-projective-space).
- Boyutu $n$ olan her $X \subseteq \mathbb{P}^N_k$ projektif şemasının bir dualleyici demeti vardır: $\omega^\circ_X = \mathcal{E}xt^{N-n}(\mathcal{O}_X, \omega_P)$. Bu demet gömmeye bağlı değildir (@thm:sdua-dualizing).
- Bir yerel Noether halkasında uzunluğu halkanın boyutuna eşit bir düzenli dizi varsa halka Cohen-Macaulay'dir. Boyutu $N$ olan bir $A$ düzenli yerel halkasının bir $B$ bölüm halkası için bu, $i > N - \dim B$ için $\operatorname{Ext}^i_A(B, A) = 0$ demektir (@thm:sdua-cm-ext).
- Düzenli halkalar, onların içindeki hiperyüzeyler ve tam kesişimler Cohen-Macaulay'dir. Bir noktada kesişen iki düzlem değildir (@prop:sdua-cm-rules, @ex:sdua-two-planes-depth).
- Dualite bütün derecelerde ancak ve ancak $X$ Cohen-Macaulay ise ve bütün bileşenlerinin boyutu aynı ise geçerlidir. Koşulun başka bir biçimi, $i < n$ ve büyük $q$ için $H^i(X, \mathcal{O}_X(-q)) = 0$'dır (@thm:sdua-duality).
- Bileşenlerinin boyutu en az $2$ olan normal bir projektif şema üzerinde, büyük $q$ için $H^1(X, \mathcal{O}_X(-q))$ grubu $0$'dır (@cor:sdua-enriques-severi). Demek ki bol efektif bölenler bağlantılıdır (@cor:sdua-connected).
- Bir yerel tam kesişim için $\omega^\circ_X = \omega_P|_X \otimes \Lambda^r(\mathcal{I}/\mathcal{I}^2)^\vee$'dir (@thm:sdua-local-complete-intersection). Pürüzsüz bir şema için bu, kanonik demettir (@cor:sdua-smooth); tipi $(d_1, \dots, d_r)$ olan bir tam kesişim için ise $\mathcal{O}_X(\sum d_i - N - 1)$'dir.
- Boyutları aynı olan projektif şemaların sonlu bir $f : X \to Y$ morfizması için $f_\ast\omega^\circ_X = \mathcal{H}om(f_\ast\mathcal{O}_X, \omega^\circ_Y)$'dir (@prop:sdua-finite).
- Pürüzsüz bir projektif eğri üzerinde $H^1$, rasyonel kesitler modülünde esas kısımların uzayıdır. $H^1(C, \Omega_C) \to k$ izi rezidülerin toplamıdır ve bu toplam her rasyonel form için $0$'dır (@prop:sdua-repartitions, @thm:sdua-residues).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Ext}^i_X(\mathcal{F}, \mathcal{G})$ | $\operatorname{Hom}(\mathcal{F}, -)$'nin modül demetleri üzerindeki türetilmiş funktörleri | @sec:sdua-ext |
| $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$ | $\operatorname{Ext}$ demetleri, yani $\mathcal{H}om(\mathcal{F}, -)$'nin türetilmiş funktörleri | @sec:sdua-ext |
| $V^\vee$ | bir vektör uzayının $\operatorname{Hom}_k(V, k)$ duali | @sec:sdua-projective-space |
| $\omega^\circ_X$ | bir $X$ projektif şemasının dualleyici demeti | @sec:sdua-dualizing |
| $\operatorname{tr}(\alpha)$ | bir $\alpha \in H^n(X, \omega^\circ_X)$ sınıfının izi, $k$'nin bir elemanı | @sec:sdua-dualizing |
| $k(P)$ | $P$'deki kalan sınıfı cismi; biricik sıfırdan farklı sapı $P$'de olan bir demet olarak | @sec:sdua-ext |
| $\Omega_K$ | fonksiyon cismi $K$ olan bir eğrinin rasyonel diferansiyel formları | @sec:sdua-residues |
| $\operatorname{Res}_P\omega$ | bir rasyonel formun bir noktadaki rezidüsü | @sec:sdua-residues |
| $\operatorname{Tr}(\omega)$ | eğrilerin sonlu bir morfizması altında bir formun izi | @sec:sdua-residues |
| $f^!$ | has bir $f$ morfizması için $Rf_\ast$'ın sağ eşleniği | @sec:sdua-grothendieck |
