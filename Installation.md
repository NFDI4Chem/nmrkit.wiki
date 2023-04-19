### Dependencies
- Fast API
- Uvicorn

<!--- CDK --->
- OpenJDK-11-jre
- CDK-2.8
- jpype1==1.4.1
- pystow>=0.4.9

<!--- RDKit --->
- RDKit >= 2022.09.4
- HOSE_code_generator @ git+https://github.com/Ratsemaat/HOSE_code_generator

### Setup:

### Local Development

```bash
git clone https://github.com/NFDI4Chem/nmr-predict.git
cd nmr-predict
git checkout development
pip install -r requirements.txt
# install JAVA and set JAVE_HOME
uvicorn app.main:app --port 8080 --reload
```

#### Using Docker

- Install docker desktop and start. Build Docker image (installs all dependencies) and start container:

```bash
docker build -t nmr-predict .
docker run -d -p 80:80 nmr-predict
```

You can check out swagger docs by browsing to 

```
http://localhost:8080
```