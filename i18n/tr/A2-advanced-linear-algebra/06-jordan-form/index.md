---
title: Jordan biçimi
source: content/A2-advanced-linear-algebra/06-jordan-form/index.md
source_hash: "d14a221d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Benzer iki matrisin karakteristik polinomu da minimal polinomu da aynıdır. Bunun karşıtı yanlıştır. Şu iki nilpotent $4 \times 4$ matrisini alın:
$$ N_1 = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}, \qquad N_2 = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}. $$
İkisinde de $\chi = x^4$ ve $m = x^2$ olur. Ama $N_1$'in rankı $2$, $N_2$'nin rankı $1$'dir ve benzer matrislerin rankı aynıdır. Yani $N_1$ ve $N_2$ benzer değildir. Nilpotent bir $4 \times 4$ matris beş biçimden birindedir. $4$'ü pozitif tam sayıların toplamı olarak yazmanın her yolu için bir biçim vardır (@fig:jor-opening). Nilpotent bir matrisin kuvvetlerinin rankları, onun biçimini belirler.

::: figure fig:jor-opening {fig=a2-jor-opening width=1.0}
Beş nilpotent $4 \times 4$ Jordan matrisi, $4$'ün her bölüntüsü için bir tane. Her matrisin üstünde onun nokta diyagramı vardır: her blok için, blok kadar uzun bir nokta sütunu. Metindeki $N_1$ ve $N_2$ matrisleri üçüncü ve dördüncü matristir.
:::

Bu bölüm, karakteristik polinomu parçalanan her operatör için, yani her karmaşık matris için aynısının geçerli olduğunu ispatlar. Uygun bir tabanda $T$'nin matrisi blok köşegendir. Her bloğun köşegeninde tek bir $\lambda$ özdeğeri vardır ve köşegenin hemen üstünde birler bulunur. Buna Jordan biçimi denir. İki matris ancak ve ancak Jordan biçimleri aynı ise benzerdir. $A - \lambda I$ kuvvetlerinin rankları da taban aramadan biçimi verir. İspat, $V$'yi Bölüm 5'teki birincil ayrışımla $T$'nin genelleştirilmiş özuzaylarına ayırır. Bunların her birinde $T - \lambda I$ nilpotenttir ve asıl iş tek bir nilpotent operatörün yapısıdır.

Jordan biçimi hesap da yapar. Bir Jordan bloğunun kuvveti ya da üsteli için açık bir formül vardır. Bu yüzden Jordan biçimi $x' = Ax$ denkleminin her çözümünü ve genel kararlılık testini verir. Kayan noktalı hesapta iyi çalışmaz: bir matristeki küçük bir değişiklik Jordan biçimini değiştirebilir. Kısım 6.6 bunun ne kadar olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir operatörün genelleştirilmiş özuzaylarını bulmak ve $V$'yi bunlara ayırmak;
- bir nilpotent operatör için zincirlerden oluşan bir taban bulmak ve kuvvetlerinin ranklarından nokta diyagramını çizmek;
- karakteristik polinomu parçalanan her operatörün bir Jordan biçimi olduğunu ve bu biçimin blokların sırası farkıyla tek olduğunu ispatlamak;
- $A - \lambda I$ kuvvetlerinin ranklarına bakarak iki matrisin benzer olup olmadığına karar vermek;
- Jordan biçiminin neden kayan noktalı hesapla değil de kesin hesapla bulunduğunu açıklamak;
- bir matrisin kuvvetlerini ve üstelini Jordan biçiminden hesaplamak ve her $A$ için $x' = A x$ sisteminin kararlılığına karar vermek;
- gerçek bir matrisin gerçek Jordan biçimini yazmak.

## Ön koşullar

A1'den şunları kullanırız: [[eigenvalue|özdeğerler]], [[eigenspace|özuzaylar]], [[algebraic-multiplicity|cebirsel]] ve [[geometric-multiplicity|geometrik katlılıklar]], bir matrisin [[rank-of-matrix|rankı]], [[similar-matrices|benzer matrisler]], [[matrix-exponential|matris üsteli]] ve $x' = Ax$ [[stable|kararlı]] sistemleri. D1'den bir tam sayının bölüntülerini ve eşlenik bölüntüyü kullanırız, ancak Kısım 6.5 gereken bilgileri hatırlatır. Bölüm 4'ten [[invariant-subspace|değişmez alt uzayları]] ve direkt toplamları kullanırız. Bölüm 5'ten [[minimal-polynomial|minimal polinomu]], [[nilpotent-operator|nilpotent operatörleri]], birincil ayrışımı ve [[jordan-chevalley-decomposition|Jordan-Chevalley ayrışımını]] kullanırız.
