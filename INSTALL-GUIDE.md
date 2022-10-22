## Install Guide

### Quick Start for `Google Colabotory`
- `Google Colabotory` 환경에서 아래 코드를 실행하여 간단하게 `TEANAPS`를 설치하고 활용할 수 있습니다.
- 링크를 통해 설치용 `Jupyter Notebook` 파일(install.ipynb)을 `Google Colabotory`로 열 수 있습니다. [(Link)](https://colab.research.google.com/github/fingeredman/teanaps/blob/master/install.ipynb)
- `Google Colabotory` 활용방법은 [가이드 문서](https://github.com/fingeredman/teanaps-documents/blob/main/install_guide/teanaps_install_guide_colab_20220723_v1.0.pdf)를 참고해주세요.

  > Python Code (in Jupyter Notebook) :
  > ```python
  > !git clone https://github.com/fingeredman/teanaps.git
  > !python "teanaps/teanaps_setup.py"
  > ```

### `Docker` for Everyone
- `Docker` 이미지를 활용해 가상환경을 구성하여 `TEANAPS`를 활용할 수 있습니다.
- `Docker` 활용방법은 가이드 문서를 참고해주세요. ([Windows](https://github.com/fingeredman/teanaps-documents/blob/main/install_guide/teanaps_install_guide_docker_win_20220723_v1.0.pdf)/[macOS](https://github.com/fingeredman/teanaps-documents/blob/main/install_guide/teanaps_install_guide_docker_mac_20220723_v1.0.pdf))

  #### 이미지 다운로드 (최신 이미지 업데이트)
  > Windows CMD or macOS Terminal :
  > ```bash
  > docker pull fingeredman/teanaps-ubuntu:latest
  > ```

  #### 컨테이너 생성 및 실행
  > Windows CMD or macOS Terminal :
  > ```bash
  > docker run -it -p 8888:8888 --name teanaps-ubuntu fingeredman/teanaps-ubuntu:latest
  > ```

  #### 컨테이너 생성 및 실행 (Local 폴더 연결)
  > Windows CMD or macOS Terminal :
  > ```bash
  > docker run -it -p 8888:8888 -v [Local 폴더 경로]:/home/teanaps_home/workspace/local --name teanaps-ubuntu fingeredman/teanaps-ubuntu:latest
  > ```

  > Notes :  
  > - [Local 폴더 경로]에 공백이 포함되는 경우 전체 경로를 큰따옴표("C:\Windows\...")로 감싸주세요.

  #### 컨테이너 환경에서 Local 환경으로 나가기
  > Windows CMD or macOS Terminal :
  > ```bash
  > exit
  > ```

  #### 컨테이너 시작 및 컨테이너 접속
  > Windows CMD or macOS Terminal :
  > ```bash
  > docker start teanaps-ubuntu
  > docker attach teanaps-ubuntu
  > ```

  #### 컨테이너 종료
  > Windows CMD or macOS Terminal :
  > ```bash
  > docker container stop teanaps-ubuntu
  > ```

  #### 컨테이너 삭제
  > Windows CMD or macOS Terminal :
  > ```bash
  > docker container rm teanaps-ubuntu
  > ```

  #### `TEANAPS` 라이브러리 업데이트
  > Windows CMD or macOS Terminal :
  > ```bash
  > cd /home/teanaps_home/anaconda3/lib/python3.7/site-packages
  > rm -r teanaps
  > git clone https://github.com/fingeredman/teanaps.git
  > ```

  #### 컨테이너 내 `Jupyter Notebook` 실행
  > Windows CMD or macOS Terminal :
  > ```bash
  > jupyter notebook --ip=0.0.0.0 --port=8888 --allow-root
  > ```

  > Notes :  
  > - 명령어 실행 후 아래 출현하는 URL을 Local 환경의 Chrome 브라우저에 입력하면 `Jupyter Notebook`에 접속할 수 있습니다.
  > - Local 환경에 별도 설치된 `Jupyter Notebook`이 실행되고 있다면 종료해주세요.

### Requirements
- [PyTorch](https://pytorch.org/) - *conda install pytorch=1.6.0*
- [Gensim](https://pypi.org/project/gensim/) - *pip install gensim==3.8.3*
- [NLTK](https://www.nltk.org/install.html) - *pip install nltk*

  > Python Code (in Jupyter Notebook) :
  > ```python
  > import nltk
  > nltk.download('punkt')
  > nltk.download('averaged_perceptron_tagger')
  > nltk.download('wordnet')
  > nltk.download('omw-1.4')
  > ```

- [Plotly](https://plot.ly/python/getting-started/) - *pip install plotly==2.7.0*
- [PyLDAvis](https://pypi.org/project/pyLDAvis/) - *pip install pyldavis==2.1.2*
- [Wordcloud](https://pypi.org/project/wordcloud/) - *pip install wordcloud*
- [xlwt](https://pypi.org/project/xlwt/) - *pip install xlwt*
- [Jpype](https://pypi.org/project/JPype1/) - *pip install jpype1==0.7.1*
- [KoNLPy](http://konlpy.org/en/latest/#getting-started) - *pip install konlpy==0.5.1*
- [newspaper](https://pypi.org/project/newspaper3k/) - *pip install newspaper3k*
- [sumy](https://pypi.org/project/sumy/) - *pip install sumy*
- [SoyNLP](https://github.com/lovit/soynlp) - *pip install soynlp*
- [PyTorch-CRF](https://pypi.org/project/pytorch-crf/) - *pip install pytorch-crf*
- [PyTorch-Transformers](https://pypi.org/project/pytorch-transformers/) - *pip install pytorch-transformers*
- [Transformers](https://pypi.org/project/transformers/) - *pip install transformers*
- [GluonNLP](https://pypi.org/project/gluonnlp/) - *pip install gluonnlp*
- [pytorch-pretrained-bert](https://pypi.org/project/pytorch-pretrained-bert/) - *pip install pytorch-pretrained-bert*
- [mxnet](https://pypi.org/project/mxnet/) - *pip install --upgrade mxnet>=1.5.0*
  - M1 Mac 사용자의 경우 링크 참조하여 별도설치 필요함 ([LINK](https://mxnet.apache.org/versions/1.9.0/get_started/osx_setup.html))
- [iGraph](https://pypi.org/project/igraph-python/) - *pip install python-igraph*
- [pdfminer](https://pypi.org/project/pdfminer/) - *pip install pdfminer*
- [docx2txt](https://pypi.org/project/docx2txt/) - *pip install docx2txt*
- [python-pptx](https://python-pptx.readthedocs.io/en/latest/) - *pip install python-pptx*
- [networkx](https://networkx.org/) - *pip install networkx*
- [hdbscan](https://hdbscan.readthedocs.io/en/latest/) - *pip install hdbscan*
- [Korean Sentence Splitter](https://github.com/hyunwoongko/kss?fbclid=IwAR2G4Ym3OwQOeouTokpjTMXo49vpZGuF5mYS7GUsmTSpKehXvDrCqSj-Zhk#korean-sentence-splitter) - *pip install kss*
- [JobLib]() - *pip install joblib==1.1.0*
- [mecab](https://bitbucket.org/eunjeon/mecab-ko/src/master/) - *Install MeCab for [Mac/Linux](https://bitbucket.org/eunjeon/mecab-ko-dic/src/master/), or [Windows](https://cleancode-ws.tistory.com/97)*  
	- Windows 운영체제 설치 시 현재 파이썬 버전이 3.8인 경우 *.whl 파일 다운로드 [(Link)](https://github.com/Pusnow/mecab-python-msvc/releases)