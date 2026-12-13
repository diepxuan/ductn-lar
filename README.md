# ductn-lar

Debian source package độc lập cho wrapper `lar` — chuyển tiếp tới `ductn php:lar`.

- **Package:** `ductn-lar`
- **CLI:** `lar`
- **Chức năng:** chuyển tiếp tới `ductn php:lar`
- **Runtime dependency:** `ductn`
- **Version:** `1.0.0+<distrib>~<release>` (ghim theo codename)
- **PPA:** https://ppa.diepxuan.com

## Vì sao tách repo riêng

Trước đây `ductn-lar` nằm trong repo `diepxuan/management` tại thư mục
`packages/ductn-lar/`, build chung một pipeline. Cách đó có lỗi:

**Version cố định `1.0.0+ppa~1` khiến reprepro bỏ qua.** reprepro dùng khoá
`(package, version, codename)`, nên khi version không đổi nó in:

```
Skipping inclusion of 'ductn-lar' '1.0.0+ppa~1' in 'jammy|main|amd64',
as it has already '1.0.0+ppa~1'.
```

Kết quả: package chỉ vào được 4/10 codename (bullseye, bookworm, trixie, focal —
những nơi build chạy lần đầu sau 2026-07-03). Trên buster, bionic, jammy, noble,
oracular, plucky thì không bao giờ có, nên meta package `lar` (vốn
`Depends: ductn-lar`) cài không được.

Tách ra repo riêng và ghim version theo codename (`src/build.sh`) giải quyết
triệt để: mỗi codename có `.deb` riêng, reprepro không bỏ qua.

## Cấu trúc

```
.
├── .github/workflows/main.yml   Build + publish
└── src/
    ├── build.sh                 Build script (version theo codename)
    ├── debian/                  Debian packaging metadata
    └── usr/bin/lar             Wrapper script
```

## Build local

```bash
cd src
bash build.sh
```

Artifact nằm trong `src/dists/`. Script không `dput` — publish do reprepro
trong `diepxuan/.github` đảm nhiệm.

## Migration từ `lar`

`debian/control` khai `Provides/Conflicts/Replaces: lar` để thay package cũ
tên `lar` (nay là transitional package trong repo `management`).
