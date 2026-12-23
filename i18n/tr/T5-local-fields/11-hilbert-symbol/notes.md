---
title: "Notlar"
source: content/T5-local-fields/11-hilbert-symbol/notes.md
source_hash: "6e633eb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert sembolünü, sayı cisimleri üzerine 1897 tarihli raporunda tanıttı [@hilbert1897]. Onu bir asalın kuvvetleri modülünde normlarla tanımladı ve amacı kuadratik karşılıklılık yasasıydı. Bütün sembollerin çarpımının $1$ olduğu önermesi, onun bu yasaya verdiği biçimdir. Elinde $\mathbb{Q}_p$ cisimleri yoktu. Hensel onları aynı yıllarda yarattı.

Hasse, Hensel'in öğrencisiydi. $\mathbb{Q}$ üzerindeki kuadratik formları aldı ve bir formun temsil ettiği sayıları bulmak için onlara bütün tamlamalarda baktı [@hasse1923]. Formların sınıfları, aynı yıldaki ikinci bir makalenin konusuydu. Bir yıl sonra bütün sayı cisimleri üzerinde çalıştı [@hasse1924]. Orada ona $\mathbb{Q}_2$'nin sonlu genişlemeleri üzerindeki sembol gerekti.

Witt 1937'de konuyu değiştirdi [@witt1937]. Matrislerin yerine, üzerinde bir kuadratik form olan bir vektör uzayı koydu ve sadeleştirme teoremini karakteristiği $2$ olmayan her cisim üzerinde ispatladı. Makalesinde bir cisim üzerindeki bütün formların anizotrop kısımları bir halka oluşturur. $\mathbb{Q}_p$ için bu halkanın eleman sayısı, rankı $0$ olan formla birlikte, anizotrop sınıfların sayısıdır. Tek sayı olan $p$ için bu $4 + 6 + 4 + 1 + 1 = 16$, $p = 2$ için ise $32$'dir.

## Buradan nereye

Bölüm 12 yerleri bir araya getirir. Hilbert'in çarpım formülünü ve Hasse ile Minkowski'nin teoremini ispatlar: $\mathbb{Q}$ üzerindeki bir kuadratik formun, $\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde aşikâr olmayan bir sıfırı varsa $\mathbb{Q}$ üzerinde de vardır. $\mathbb{Q}_p$ üzerinde $5 = 2^2 + 1$ değişkenden itibaren her zaman bir sıfır vardır. Daha yüksek dereceli formlar için bu soru zordur. Bölüm 10 onu ele alır ve $\mathbb{Q}_2$ üzerinde aşikâr olmayan hiçbir sıfırı olmayan, $18$ değişkenli ve derecesi $4$ olan bir form gösterir.

T6'da sembol, karşılıklılık dönüşümünün özel bir durumu olur: $(a, b)$, $b$'ye ait olan otomorfizmanın $\sqrt a$ üzerinde nasıl etki ettiğini söyler. $K$, $n$-inci birim kökleri içeriyorsa $n$-inci kökler için böyle bir sembol vardır.

Mathlib'de bir halka üzerindeki kuadratik formlar vardır ve $2$ tersinirse bir cisim üzerindeki her formun köşegen bir forma denk olduğu ispatlanır (`QuadraticForm.equivalent_weightedSumSquares`). $\mathbb{R}$ üzerinde eylemsizlik yasası ve `QuaternionAlgebra` olarak kuaterniyon cebirleri vardır [@mathlib2026]. Orada Hilbert sembolü, Hasse değişmezi ya da Witt'in bir teoremini bulamadık.

## Başka kitaplar

[@serre1973, Bölüm III ve IV] $\mathbb{Q}_p$ için kısa ve eksiksizdir. Formülleri, @prop:lqfm-direct gibi, karelerden ispatlar. [@cassels1978, Bölüm 1-4] aynı teoriyi içerir ve $\mathbb{Z}_p$ ve $\mathbb{Z}$ üzerindeki formlarla devam eder. [@lam2005, Bölüm I ve VI] Witt halkasıyla birlikte herhangi bir cisim üzerindeki formların cebirsel teorisini, sonra da kuaterniyon cebirleriyle birlikte yerel cisimleri içerir.
