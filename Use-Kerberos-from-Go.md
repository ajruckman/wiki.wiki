See: https://docs.oracle.com/cd/E41633_01/pt853pbh1/eng/pt/tsec/task_EnablingKerberosAuthenticationinFirefox-836673.html

### Create account in "Managed Service Accounts" with username gokrb and password Ywxq8q4y8Z.

```powershell
setspn.exe -A HTTP/ajr-desktop.household.ruckman.co gokrb

ktpass -out gokrb.keytab -princ HTTP/ajr-desktop.household.ruckman.co@HOUSEHOLD.RUCKMAN.CO -mapuser gokrb -mapOp set -pass Ywxq8q4y8Z -crypto all -pType KRB5_NT_PRINCIPAL
```

### Copy gokrb.keytab to project

Example: https://github.com/jcmturner/gokrb5/blob/a6e3edd1c8a0d5de29752fdd37e7483a264c76ff/examples/httpServer.go

```go
kt, err := keytab.Load("./web/gokrb.keytab")
liberr.Err(err)
l := log.New(os.Stderr, "GOKRB5 Service: ", log.Ldate|log.Ltime|log.Lshortfile)
th := http.HandlerFunc(Index)
mux := http.NewServeMux()
mux.Handle("/", spnego.SPNEGOKRB5Authenticate(th, kt, service.Logger(l)))
log.Fatal(http.ListenAndServe(":80", mux))
```