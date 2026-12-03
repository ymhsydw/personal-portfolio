[README.md](https://github.com/user-attachments/files/35793535/README.md)
# Personal Portfolio

독립형 정적 포트폴리오 사이트입니다. 노션 API나 외부 런타임에 의존하지 않습니다.

## GitHub Pages 배포
1. ZIP 압축을 풉니다.
2. 저장소 최상위에 `index.html`, `assets/`, `pages/`, `README.md`를 업로드합니다.
3. GitHub 저장소의 Settings → Pages로 이동합니다.
4. Deploy from a branch를 선택하고 배포 브랜치의 `/ (root)`를 지정합니다.
5. 저장 후 생성된 GitHub Pages 주소로 접속합니다.

## 구성
- `index.html`: 포트폴리오 메인
- `pages/`: 내보내기 HTML 원본 콘텐츠를 보존한 페이지
- `assets/`: 이미지 WebP 변환본 및 project.tm
- 내부 페이지 링크는 사이트 내부 경로로 연결되도록 수정했습니다.
- 페이지 내 이미지는 클릭하면 확대됩니다.

## 참고
원본 내보내기에 포함된 HTML 페이지와 로컬 이미지, `project.tm` 파일을 포함했습니다. 외부 사이트(YouTube, Canva, Colab 등) 링크는 원래 목적지로 유지됩니다.
