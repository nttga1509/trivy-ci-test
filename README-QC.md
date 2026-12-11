# R-SCA-PUB additions (VAS Hub QC)
Copy these files into the root of your fork of https://github.com/aquasecurity/trivy-ci-test, commit, and tag v1.
- config/test-secrets.env, config/test_key.pem : fake TEST secrets -> Trivy Secret findings (T5, T10)
- services/api/Pipfile.lock : copy of Pipfile.lock -> same vulnerability in two manifest files (T9, T11)
All values are fake. If GitHub push protection blocks the push, allow it as a test value.
