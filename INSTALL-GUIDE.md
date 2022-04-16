## `TEANAPS` Install Guide

### Quick Start for `Google Colabotory`
- `Google Colabotory` 환경에서 아래 코드를 실행하여 간단하게 `TEANAPS`를 설치하고 활용할 수 있습니다.
- 링크를 통해 설치용 `Jupyter Notebook` 파일(install.ipynb)을 `Google Colabotory`로 열 수 있습니다. [(Link)](https://colab.research.google.com/github/fingeredman/teanaps/blob/master/install.ipynb)
- `Google Colabotory` 활용방법은 [가이드 문서](https://github.com/fingeredman/teanaps/raw/master/document/introduction/teanaps_with_google_colab_20210611_v1.0.pdf)를 참고해주세요.
- 로컬 환경에 철치가 필요하신 경우, 아래 `Requirements`에 명시된 라이브러리를 설치 후 `Git Clone` 또는 `Download ZIP`을 통해 `TEANAPS` 라이브러리를 다운로드해주시기 바랍니다.
- [`teanaps_setup.py`](https://github.com/fingeredman/teanaps/blob/master/teanaps_setup.py) 파일은 `Google Colabotory` 환경에서의 `TEANAPS` 설치파일로 로컬환경 설치를 지원하기 위한 파일이 아닙니다.
- 본 라이브러리는 `pip`를 통한 설치를 지원하지 않습니다.
- 본 라이브러리는 `Google Colabotory` 환경에 최적되어있으며, `Windows 운영체제`에서는 일부 기능에 제한이 있을 수 있습니다.

> Python Code (in Jupyter Notebook) :
> ```python
> !git clone https://github.com/fingeredman/teanaps.git
> !python "teanaps/teanaps_setup.py"
> ```

### Install `TEANAPS`
1. [Python Anaconda 3.x](https://www.anaconda.com/products/individual) 설치
2. [JAVA JDK](https://www.oracle.com/java/technologies/downloads/) 설치 및 환경변수 설정 ([LINK](https://velog.io/@soo-im/konlpy-%EC%84%A4%EC%B9%98-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0%EC%B1%85-%EC%95%84%EB%82%98%EC%BD%98%EB%8B%A4-JPYPE))
3. [Microsoft C++ Build Tools 설치](https://visualstudio.microsoft.com/ko/visual-cpp-build-tools/) (Only for Windows)
4. [Requirements](https://github.com/fingeredman/teanaps/wiki/INSTALL-GUIDE#requirements) 라이브러리 설치 - 위에서 아래 순으로 설치 권장
5. TEANAPS 라이브러리 [다운로드](https://github.com/fingeredman/teanaps/archive/refs/heads/master.zip)
6. 다운로드 파일 압축해제 후 폴더명을 `teanaps-master`에서 `teanaps`로 변경
7. 이름 변경된 `teanaps` 폴더를 분석할 `Jupyter Notebook` 파일과 같은 폴더 경로로 이동
   - 또는 환경변수 지정된 폴더로 이동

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
- [PyLDAvis](https://pypi.org/project/pyLDAvis/) - *pip install pyldavis*
- [Wordcloud](https://pypi.org/project/wordcloud/) - *pip install wordcloud*
- [xlwt](https://pypi.org/project/xlwt/) - *pip install xlwt*
- [Jpype](https://pypi.org/project/JPype1/) - *pip install jpype1*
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
- [mecab](https://bitbucket.org/eunjeon/mecab-ko/src/master/) - *Install MeCab for [Mac/Linux](https://bitbucket.org/eunjeon/mecab-ko-dic/src/master/), or [Windows](https://cleancode-ws.tistory.com/97)*  
	- Windows 운영체제 설치 시 현재 파이썬 버전이 3.8인 경우 *.whl 파일 다운로드 [(Link)](https://github.com/Pusnow/mecab-python-msvc/releases)