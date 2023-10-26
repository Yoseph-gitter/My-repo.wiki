private static final Logger logger = LogManager.getLogger(DriverProperties.class.getName());
    public String runningMode;
    public String browserName;
    public String browserVersion;
    public String platformName;
    public String headless;
    public String acceptInsecureCert;
    public String javascriptEnabled;
    public String screenResolution;
    public String remoteUrl;
    public String username;
    public String accessKey;
    public String tunnel;
    public String parentTunnel;
    public String tunnelIdentifier;
    public String extendedDebugging;
    public String timeZone;
    public String testName;
    public String w3c;
    public String enablePrivateNetworkAccessPreflights;
    public List<String> chromeArgumentList;
    public String downloadPath;
    public String downloadPromptsEnabled;
    public List<String> additionalProperties;

    public DriverProperties() {
    }

    public DriverProperties(DriverProperties driverProperties) {
        Field[] var2 = DriverProperties.class.getFields();
        int var3 = var2.length;

        for(int var4 = 0; var4 < var3; ++var4) {
            Field field = var2[var4];

            try {
                field.set(this, field.get(driverProperties));
            } catch (IllegalAccessException var7) {
                logger.warn(String.format("Failed to copy the value for field [%s]", field.getName()));
            }
        }

    }

    public String getRunningMode() {
        return this.runningMode;
    }

    public void setRunningMode(String runningMode) {
        this.runningMode = runningMode;
    }

    public String getBrowserName() {
        return this.browserName;
    }

    public void setBrowserName(String browserName) {
        this.browserName = browserName;
    }

    public String getBrowserVersion() {
        return this.browserVersion;
    }

    public void setBrowserVersion(String browserVersion) {
        this.browserVersion = browserVersion;
    }

    public String getPlatformName() {
        return this.platformName;
    }

    public void setPlatformName(String platformName) {
        this.platformName = platformName;
    }

    public String getHeadless() {
        return this.headless;
    }

    public void setHeadless(String headless) {
        this.headless = headless;
    }

    public String getAcceptInsecureCert() {
        return this.acceptInsecureCert;
    }

    public void setAcceptInsecureCert(String acceptInsecureCert) {
        this.acceptInsecureCert = acceptInsecureCert;
    }

    public String getJavascriptEnabled() {
        return this.javascriptEnabled;
    }

    public void setJavascriptEnabled(String javascriptEnabled) {
        this.javascriptEnabled = javascriptEnabled;
    }

    public String getScreenResolution() {
        return this.screenResolution;
    }

    public void setScreenResolution(String screenResolution) {
        this.screenResolution = screenResolution;
    }

    public String getRemoteUrl() {
        return this.remoteUrl;
    }

    public void setRemoteUrl(String remoteUrl) {
        this.remoteUrl = remoteUrl;
    }

    public String getUsername() {
        return this.username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getAccessKey() {
        return this.accessKey;
    }

    public void setAccessKey(String accessKey) {
        this.accessKey = accessKey;
    }

    public String getTunnel() {
        return this.tunnel;
    }

    public void setTunnel(String tunnel) {
        this.tunnel = tunnel;
    }

    public String getParentTunnel() {
        return this.parentTunnel;
    }

    public void setParentTunnel(String parentTunnel) {
        this.parentTunnel = parentTunnel;
    }

    public String getTunnelIdentifier() {
        return this.tunnelIdentifier;
    }

    public void setTunnelIdentifier(String tunnelIdentifier) {
        this.tunnelIdentifier = tunnelIdentifier;
    }

    public String getExtendedDebugging() {
        return this.extendedDebugging;
    }

    public void setExtendedDebugging(String extendedDebugging) {
        this.extendedDebugging = extendedDebugging;
    }

    public String getTimeZone() {
        return this.timeZone;
    }

    public void setTimeZone(String timeZone) {
        this.timeZone = timeZone;
    }

    public String getTestName() {
        return this.testName;
    }

    public void setTestName(String testName) {
        this.testName = testName;
    }

    public String getW3c() {
        return this.w3c;
    }

    public void setW3c(String w3c) {
        this.w3c = w3c;
    }

    public String getEnablePrivateNetworkAccessPreflights() {
        return this.enablePrivateNetworkAccessPreflights;
    }

    public void setEnablePrivateNetworkAccessPreflights(String enablePrivateNetworkAccessPreflights) {
        this.enablePrivateNetworkAccessPreflights = enablePrivateNetworkAccessPreflights;
    }

    public List<String> getChromeArgumentList() {
        return this.chromeArgumentList;
    }

    public void setChromeArgumentList(List<String> chromeArgumentList) {
        this.chromeArgumentList = chromeArgumentList;
    }

    public String getDownloadPath() {
        return this.downloadPath;
    }

    public void setDownloadPath(String downloadPath) {
        this.downloadPath = downloadPath;
    }

    public String getDownloadPromptsEnabled() {
        return this.downloadPromptsEnabled;
    }

    public void setDownloadPromptsEnabled(String downloadPromptsEnabled) {
        this.downloadPromptsEnabled = downloadPromptsEnabled;
    }

    public List<String> getAdditionalProperties() {
        return this.additionalProperties;
    }

    public void setAdditionalProperties(List<String> additionalProperties) {
        this.additionalProperties = additionalProperties;
    }