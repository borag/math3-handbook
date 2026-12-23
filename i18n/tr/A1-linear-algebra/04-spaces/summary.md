---
title: Özet
source: content/A1-linear-algebra/04-spaces/summary.md
source_hash: "ba05efcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Vektör uzayı, Bölüm 1'deki sekiz kurala uyan bir toplama işlemi ve skalerle çarpma işlemi olan bir kümedir (@def:vector-space). Sıfır vektörü ve her bir negatif vektör tektir. $0\mathbf{v} = \mathbf{0}$, $c\mathbf{0} = \mathbf{0}$ ve $(-1)\mathbf{v} = -\mathbf{v}$ eşitlikleri bu kurallardan çıkar.
- $\mathbb{R}^n$, $\mathbb{R}^{m \times n}$ ve $\mathcal{P}_n$ uzayları sayı listeleri üzerinde işler. Herhangi bir $S$ kümesi üzerindeki fonksiyonlar, işlemleri nokta nokta alınarak $\mathcal{F}(S)$ vektör uzayını oluşturur. Diziler, $S = \{0, 1, 2, \dots\}$ durumudur.
- Alt uzay, aynı işlemlerle kendisi de bir vektör uzayı olan bir alt kümedir. Alt uzay testi: küme $\mathbf{0}$'ı içermeli, toplamlar ve katlar altında kapalı olmalıdır (@thm:subspace-test). Homojen doğrusal denklemlerin çözümleri her zaman bir alt uzay oluşturur.
- Bir vektör listesinin germesi, bu vektörleri içeren en küçük alt uzaydır (@thm:span-smallest). Germe değişmeden, germenin bir vektörü listeye eklenebilir ve listenin, öbürlerinin bir bileşimi olan bir vektörü listeden çıkarılabilir.
- Sütun uzayı $C(A)$, $A$'nın sütunlarının germesidir, yani bütün $A\mathbf{x}$ vektörlerinin kümesidir. $A\mathbf{x} = \mathbf{b}$ sisteminin çözümü ancak ve ancak $\mathbf{b}$, $C(A)$ içindeyse vardır. Sıfır uzayı $N(A)$, $A\mathbf{x} = \mathbf{0}$ denkleminin çözümlerinin kümesidir.
- Yok etme ikisini de bulur: temel çözümler $N(A)$'yı gerer ve yok etme uygulanmış $[A \mid \mathbf{b}]$ matrisinin sıfır satırları $C(A)$ için denklemler verir. Satır işlemleri $N(A)$'yı korur ve $C(A)$'yı değiştirir.
- Alt uzayların toplamı $U + W$ ve kesişimi $U \cap W$ alt uzaydır. Birleşim genel olarak alt uzay değildir. Her vektör tek bir biçimde ayrışıyorsa toplam direkt toplamdır ve $U \oplus W$ yazılır. Bu, ancak ve ancak $U \cap W = \{\mathbf{0}\}$ olduğunda geçerlidir (@thm:direct-sum-criterion).
- Cisim, olağan toplama, çarpma ve bölme kurallarına sahip bir sayı sistemidir. Vektör uzayları, yok etme ve bu bölümün sonuçları $\mathbb{Q}$, $\mathbb{C}$ ya da $\mathbb{F}_2$ gibi herhangi bir cisim üzerinde işler.
- Hamming kodu, $\mathbb{F}_2$ üzerinde bir $3 \times 7$ matrisin sıfır uzayıdır. Alınan bir kelimenin sendromu, tek bir hatanın yerindeki $H$ sütunudur, bu yüzden tek bir hata düzeltilebilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{P}_n$ | derecesi en çok $n$ olan polinomların vektör uzayı | @sec:examples |
| $\mathcal{P}$ | bütün polinomların vektör uzayı | @sec:examples |
| $\mathcal{F}(S)$ | bir $S$ kümesinden $\mathbb{R}$'ye giden fonksiyonların vektör uzayı | @sec:examples |
| $C(A)$ | $A$'nın sütun uzayı, sütunlarının germesi | @sec:column-and-null-space |
| $N(A)$ | $A$'nın sıfır uzayı, $A\mathbf{x} = \mathbf{0}$ denkleminin çözümleri | @sec:column-and-null-space |
| $U + W$ | iki alt uzayın toplamı | @sec:subspace-sums |
| $U \cap W$ | iki alt uzayın kesişimi | @sec:subspace-sums |
| $U \oplus W$ | iki alt uzayın direkt toplamı | @sec:subspace-sums |
| $\mathbb{Q}$ | rasyonel sayıların cismi | @sec:other-fields |
| $\mathbb{F}_2$ | 0 ve 1 olmak üzere iki elemanlı, $1 + 1 = 0$ olan cisim | @sec:other-fields |
