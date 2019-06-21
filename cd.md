
```bash
while true
do
    #run
    echo "infinite loops [ hit CTRL+C to stop]"
    # exit when there is update
	
	if [[ -f update/facepay.jar ]]; then
        echo "update/facepay.jar exists"
    else
        echo "update/facepay.jar does NOT exist"
    fi


	echo "mv facepay-update.jar facepay.jar"
    mv update/facepay.jar facepay.jar
    echo "5s pause before running...."
    sleep 5s

	echo "java -jar facepay.jar"
    java -jar facepay.jar --bfps.enableAutoUpdate=true
    echo "5s pause before repeating loop...."
    sleep 5s
done
```

```java
@Component
public class FacepayUpdateCheck {
    private static final Logger logger = LoggerFactory.getLogger(FacepayUpdateCheck.class);

    @Autowired
    FacePaymentConfig config;

    @Scheduled(fixedRate = 60000) // 1 min
    public void checkUpdate(){
        if (!config.isEnableAutoUpdate()){
            return;
        }
        File f = new File("./update/facepay.jar");
        if (f.exists()){
            logger.warn("{} exists. Exiting ...", f);
            System.exit(-1);
        }
    }

}

```