> **Release channel:** `complianceEarlyAccess`

# System Environment
*   **Product**: Synapse Spark 3.5
*   **VHD Name**: a8501243151862.vhd
*   **Vhd Release**: Spark3.5-complianceearlyaccess-2026-12-04.0-rc.1
*   **Operating System**: Azure Linux 3.0
*   **Apache Spark**: 3.5.5
*   **Java**: 11.0.33.1
*   **Scala**: 2.12.18
*   **Python**: 3.11/1.0.0
*   **Delta Lake**: 3.2.1.20260423.5.1

# Bug Fixes
|Id|Component|Description|
|-----|-----|-----|
|2415417|Conda:11.0.0|Updated Python packages to address security advisories: Critical: CVE-2026-102268, CVE-2026-111497, CVE-2026-112393, CVE-2026-112398, CVE-2026-112403, CVE-2026-112900, CVE-2026-63374, CVE-2026-79657, CVE-2026-79675, CVE-2026-96639, GHSA-6q48-6c7w-9gw2; High: CVE-2026-102266, CVE-2026-102267, CVE-2026-102271, CVE-2026-102272, CVE-2026-102273, CVE-2026-102831, CVE-2026-102925, CVE-2026-102930, CVE-2026-102937, CVE-2026-104851, CVE-2026-111064, CVE-2026-111066, CVE-2026-112390, CVE-2026-112392, CVE-2026-112397, CVE-2026-112399, CVE-2026-112400, CVE-2026-112402, CVE-2026-112404, CVE-2026-112405, CVE-2026-112406, CVE-2026-112892, CVE-2026-112893, CVE-2026-112894, CVE-2026-112895, CVE-2026-112896, CVE-2026-112897, CVE-2026-112902, CVE-2026-112940, CVE-2026-113726, CVE-2026-113732, CVE-2026-113776, CVE-2026-114134, CVE-2026-114140, CVE-2026-114145, CVE-2026-114613, CVE-2026-118669, CVE-2026-119194, CVE-2026-119195, CVE-2026-119196, CVE-2026-119197, CVE-2026-15307, CVE-2026-49272, CVE-2026-54284, CVE-2026-59893, CVE-2026-62384, CVE-2026-71491, CVE-2026-71513, CVE-2026-72818, CVE-2026-76098, CVE-2026-78680, CVE-2026-78681, CVE-2026-78682, CVE-2026-79674, CVE-2026-79676, CVE-2026-80047, CVE-2026-80206, CVE-2026-81726, CVE-2026-82397, CVE-2026-87817, CVE-2026-87819, CVE-2026-96637, CVE-2026-96640, CVE-2026-96642, CVE-2026-96643, CVE-2026-96644, CVE-2026-96778, CVE-2026-97687, CVE-2026-97689, CVE-2026-9856, GHSA-23mf-xhv8-69c2, GHSA-2g87-pp6c-29x5, GHSA-78g4-xqwv-q3g8, GHSA-c2m8-h5v5-343r, GHSA-chx6-46f5-w4vp, GHSA-f9j4-qggq-h239, GHSA-j456-xh4h-cpf2, GHSA-m64x-33q8-m5h7, GHSA-pxh4-856f-4h89, GHSA-w8jc-g24h-crhw; Medium: CVE-2026-102598, CVE-2026-102991, CVE-2026-104874, CVE-2026-114603, CVE-2026-66007, CVE-2026-85999, CVE-2026-86000|
|2244267|AzureMLExtensions:1.0.4.1, Conda:9.0.0, DSCopilot:1.3.0.1, DSCopilotInstaller:1.0.0.1, DWConnector:2.2.2.1, Delta:3.2.1.20260423.5.1, FabricDWConnector:1.0.13.1, FsspecWrapper:0.1.14.1, Impulse:1.5.214702911.2, LibraryMetadataCooker:1.0.0.1, MMLSpark:1.0.10.1, NotebookUtils:1.1.64.1, SparkSqlConnector:1.8.1.1, TokenLibrary:4.3.8.1, TridentTokenLibrary:1.9.10.1|Updates Synapse Spark 3.5 runtime dependencies and Python environments to address security vulnerabilities.|


# Components
|Name|Version|Name|Version|
|-----|-----|-----|-----|
|**AutoscaleProbe**|**3.9.11 ⬆️ 3.9.12.2**|OneLakeClientStarter|1.0.25|
|AzureMLExtensions|1.0.4.1|OnelakeSparkCatalog|0.2.7|
|**Conda**|**9.0.0 ⬆️ 11.0.0**|PostgreSQLJDBCDriver|1.0.3|
|**CosmosDBConnector**|**2.2.12 ⬆️ 2.2.14**|Python|3.11/1.0.0|
|**CSparkMetricUpdate**|**1.0.13 ⬆️ 1.0.19**|R|1.0.0|
|Delta|3.2.1.20260423.5.1|SparkAdvisor|1.0.5|
|DSCopilot|1.3.0.1|**SparkDiagnosticsLibrary**|**1.1.2 ⬆️ 1.1.3**|
|DSCopilotInstaller|1.0.0.1|SparkJobInsight|1.0.0|
|DWConnector|2.2.2.1|SparkLighter|2.0.4|
|EventHubConnector|2.3.27|SparkLineage|1.26.3|
|ExternalHiveMetastoreLibraries|0.0.7|SparklyrConnector|2.0.1|
|FabricDWConnector|1.0.13.1|SparkNativeParquetWriter|0.40.0|
|FLTSparkUtils|1.0.1|SparkRPCHistoryServer|1.6.1|
|FsspecWrapper|0.1.14.1|SparkSqlConnector|1.8.1.1|
|Genesis|0.33.1|SQLServerODBCDriver|18.1.0|
|GlutenUI|1.0.8|**SStreamOnSparkJar**|**2.4.2 ⬆️ 2.4.3**|
|HiveMetaStoreClient|1.1.21.2|TokenLibrary|4.3.8.1|
|Impulse|1.5.214702911.2|TridentCore|1.2.23|
|**KustoConnector**|**1.5.7 ⬆️ 1.5.8**|TridentTokenLibrary|1.9.10.1|
|**LibraryManager**|**1.0.8 ⬆️ 1.0.11**|Vegas|3.5.10.01|
|LibraryMetadataCooker|1.0.0.1|**Wildfire**|**1.11.10 ⬆️ 1.11.12**|
|MlflowLibrary|2.11.3.1|
|MMLSpark|1.0.10.1|
|MySQLJavaConnector|1.0.3|
|**NotebookUtils**|**1.1.64.1 ⬆️ 1.1.65.1**|

# Python Modules
|Name|Version|Name|Version|
|-----|-----|-----|-----|
|_libgcc_mutex|0.1|**python-fastjsonschema**|**2.22.1 ⬆️ 2.22.3**|
|_openmp_mutex|5.1|**python-json-logger**|**4.1.0 ⬆️ 4.2.0**|
|_py-xgboost-mutex|2.0|python-slugify|8.0.4|
|**aiodns**|**3.6.1 ⬆️ 4.0.4**|**python-tzdata**|**2026.2 ⬆️ 2026.6**|
|aiohappyeyeballs|2.6.2|pythonnet|3.0.1|
|aiosignal|1.4.0|pytokens|0.4.1|
|alabaster|1.0.0|pytorch|2.11.0|
|alsa-lib|1.2.15.3|pytorch-cpu|2.11.0|
|**anyio**|**4.12.1 ⬆️ 4.15.1**|pytorch-mutex|1.0|
|**aom**|**3.13.2 ⬆️ 3.14.0**|pytz|2025.2|
|appdirs|1.4.4|pywavelets|1.8.0|
|argon2-cffi|25.1.0|pyyaml|6.0.3|
|**argon2-cffi-bindings**|**25.1.0 ⬆️ 26.1.0**|**pyzmq**|**27.1.0 ⬆️ 27.2.0**|
|arrow|1.4.0|qdarkstyle|3.2.3|
|arrow-cpp|23.0.1|qstylizer|0.2.2|
|astropy|7.2.0|qt|6.11.0|
|**astropy-iers-data**|**0.2026.7.13.0.54.2 ⬆️ 0.2026.10.19.0.52.1**|qt-main|6.11.0|
|**asttokens**|**3.0.1 ⬆️ 3.0.2**|qt5compat|6.11.0|
|async-timeout|5.0.1|qtawesome|1.4.1|
|async_generator|1.10|qtbase|6.11.0|
|attrs|26.1.0|qtbase-devel|6.11.0|
|autopep8|2.3.2|qtconsole|5.7.1|
|aws-c-auth|0.9.4|qtdeclarative|6.11.0|
|aws-c-cal|0.9.13|qtimageformats|6.11.0|
|aws-c-common|0.12.6|qtpy|2.4.3|
|aws-c-compression|0.3.1|qtshadertools|6.11.0|
|aws-c-event-stream|0.5.9|qtsvg|6.11.0|
|aws-c-http|0.10.7|qttools|6.11.0|
|aws-c-io|0.23.3|qttranslations|6.11.0|
|aws-c-mqtt|0.13.3|qtwayland|6.11.0|
|aws-c-s3|0.11.3|qtwebchannel|6.11.0|
|aws-c-sdkutils|0.2.4|qtwebengine|6.11.0|
|aws-checksums|0.2.8|qtwebsockets|6.11.0|
|aws-crt-cpp|0.35.4|re2|2025.11.05|
|aws-sdk-cpp|1.11.720|readline|8.3|
|azure-keyvault|2026.03.01|referencing|0.37.0|
|azure-storage|2026.03.01|regex|2025.11.3|
|babel|2.18.0|requests|2.34.2|
|backports.tarfile|1.2.0|requests-oauthlib|2.0.0|
|bcrypt|5.0.0|rfc3339-validator|0.1.4|
|beautifulsoup4|4.14.3|rfc3986-validator|0.1.1|
|binaryornot|0.4.4|rhash|1.4.6|
|bitarray|3.8.0|rich|15.0.0|
|**black**|**26.3.1 ⬆️ 26.10.1**|roman-numerals-py|3.1.0|
|blas|1.0|**rpds-py**|**0.28.0 ⬆️ 2026.9.1**|
|bleach|6.4.0|rtree|1.4.1|
|**blosc**|**1.21.6 ⬆️ 1.21.7**|ruamel.yaml|0.18.16|
|bokeh|3.8.2|ruamel.yaml.clib|0.2.8|
|bottleneck|1.4.2|ruamel_yaml|0.17.21|
|**brotlicffi**|**1.2.0.1 ⬆️ 1.2.1.0**|s2n|1.6.2|
|bzip2|1.0.8|scikit-image|0.25.0|
|**c-ares**|**1.34.7 ⬆️ 1.34.8**|**scikit-learn**|**1.9.0 ⬆️ 1.9.1**|
|c-blosc2|2.22.0|scikit-learn-intelex|2023.1.1|
|**ca-certificates**|**2026.7.16 ⬆️ 2026.10.20**|scipy|1.16.0|
|cairo|1.18.4|seaborn|0.13.2|
|**certifi**|**2026.7.22 ⬆️ 2026.10.23**|secretstorage|3.5.0|
|cffi|2.1.1|**send2trash**|**1.8.3 ⬆️ 2.1.0**|
|chardet|5.2.0|setuptools|80.10.2|
|**charset-normalizer**|**3.4.7 ⬆️ 3.5.2**|shap|0.47.2|
|**click**|**8.4.2 ⬆️ 8.5.0**|shellingham|1.5.4|
|clr_loader|0.2.9|sip|6.15.1|
|cmake|4.1.2|six|1.17.0|
|comm|0.2.3|sleef|3.9.0|
|contourpy|1.3.3|slicer|0.0.8|
|cookiecutter|2.6.0|snappy|1.2.2|
|cpuonly|2.0|sniffio|1.3.1|
|cryptography|46.0.7|snowballstemmer|3.1.1|
|curl|8.17.0|sortedcollections|2.1.0|
|cycler|0.12.1|sortedcontainers|2.4.0|
|cyrus-sasl|2.1.28|**soupsieve**|**2.8.4 ⬆️ 2.9.2**|
|cython|3.2.4|sphinx|8.2.3|
|cytoolz|1.0.1|sphinxcontrib-applehelp|2.0.0|
|daal4py|2023.1.1|sphinxcontrib-devhelp|2.0.0|
|dal|2023.1.1|sphinxcontrib-htmlhelp|2.1.0|
|dask|2026.1.2|**sphinxcontrib-jsmath**|**1.0.1 ⬆️ 2.0.0**|
|dask-core|2026.1.2|sphinxcontrib-qthelp|2.0.0|
|dav1d|1.5.3|sphinxcontrib-serializinghtml|2.0.0|
|dbus|1.16.2|**spirv-tools**|**2026.1 ⬆️ 2026.4**|
|debugpy|1.8.16|**sqlalchemy**|**2.0.51 ⬆️ 2.0.52**|
|decorator|5.3.1|**sqlite**|**3.53.2 ⬆️ 3.53.4**|
|defusedxml|0.7.1|stack_data|0.6.3|
|deprecated|1.3.1|statsmodels|0.14.6|
|distributed|2026.1.2|sympy|1.14.0|
|docker-py|7.1.0|tbb|2021.8.0|
|docutils|0.21.2|tblib|3.2.2|
|**entrypoints**|**0.4 ⬆️ 0.4.2**|terminado|0.18.1|
|et_xmlfile|2.0.0|text-unidecode|1.3|
|**executing**|**2.2.1 ⬆️ 2.3.0**|**threadpoolctl**|**3.5.0 ⬆️ 3.7.0**|
|**expat**|**2.8.2 ⬆️ 2.10.0**|tifffile|2024.12.12|
|**filelock**|**3.29.4 ⬆️ 4.2.6**|tinycss2|1.5.1|
|flake8|7.3.0|tk|8.6.15|
|fmt|12.1.0|tomli|2.4.0|
|fontconfig|2.15.0|tomli-w|1.2.0|
|**fonttools**|**4.63.0 ⬆️ 4.68.0**|**toolz**|**1.1.0 ⬆️ 1.2.0**|
|**freetype**|**2.14.1 ⬆️ 2.14.3**|torchaudio|2.11.0|
|fribidi|1.0.16|torchdata|0.11.0|
|frozendict|2.4.6|torchvision|0.26.0|
|frozenlist|1.8.0|**tornado**|**6.5.6 ⬆️ 6.6**|
|fsspec_wrapper|0.1.14|tqdm|4.70.0|
|geographiclib|2.1|**traitlets**|**5.15.0 ⬆️ 5.16.1**|
|geopy|2.4.1|typed-ast|1.5.5|
|gettext|0.25.1|typer-slim|0.20.0|
|gettext-tools|0.25.1|typer-slim-standard|0.20.0|
|gflags|2.2.2|typing-extensions|4.16.0|
|giflib|5.2.2|typing_extensions|4.16.0|
|glib|2.86.3|tzdata|2026c|
|glib-tools|2.88.3|unicodecsv|0.14.1|
|glob2|0.7|unidecode|1.4.0|
|glog|0.5.0|unixodbc|2.3.14|
|gmp|6.3.0|**urllib3**|**2.7.0 ⬆️ 2.8.0**|
|gmpy2|2.3.1|utf8proc|2.6.1|
|graphite2|1.3.15|**wayland**|**1.24.0 ⬆️ 1.25.0**|
|greenlet|3.3.2|**wcwidth**|**0.8.2 ⬆️ 0.9.2**|
|h11|0.16.0|**webencodings**|**0.5.1 ⬆️ 0.6.1**|
|harfbuzz|12.3.0|websocket-client|1.8.0|
|hdf5|1.14.5|wheel|0.46.3|
|heapdict|1.0.1|whichcraft|0.6.1|
|hf-xet|1.6.0|**widgetsnbextension**|**4.0.14 ⬆️ 4.0.16**|
|html5lib|1.1|**wrapt**|**2.2.1 ⬆️ 2.5.1**|
|icu|73.1|xcb-util|0.4.1|
|imageio|2.37.2|xcb-util-cursor|0.1.5|
|imagesize|1.4.1|xcb-util-image|0.4.0|
|importlib-metadata|8.7.1|xcb-util-keysyms|0.4.1|
|importlib_metadata|8.7.1|xcb-util-renderutil|0.3.10|
|inflection|0.5.1|xcb-util-wm|0.4.2|
|**iniconfig**|**2.3.0 ⬆️ 2.3.1**|xgboost|3.0.1|
|intervaltree|3.2.1|**xkeyboard-config**|**2.44 ⬆️ 2.48**|
|invoke|3.0.3|xlrd|2.0.2|
|ipykernel|7.2.0|xlsxwriter|3.2.9|
|ipython|9.7.0|xlwt|1.3.0|
|ipython_genutils|0.2.0|xorg-libice|1.1.2|
|ipython_pygments_lexers|1.1.1|xorg-libsm|1.2.6|
|ipywidgets|8.1.7|xorg-libx11|1.8.12|
|isodate|0.7.2|xorg-libxau|1.0.12|
|jansson|2.15.0|xorg-libxcomposite|0.4.6|
|jaraco.classes|3.4.0|xorg-libxdamage|1.1.6|
|**jaraco.context**|**6.1.0 ⬆️ 6.1.2**|xorg-libxdmcp|1.1.5|
|jaraco.functools|4.4.0|**xorg-libxext**|**1.3.6 ⬆️ 1.3.7**|
|**jedi**|**0.20.0 ⬆️ 0.20.1**|xorg-libxfixes|6.0.1|
|jeepney|0.7.1|xorg-libxi|1.8.2|
|jinja2|3.1.6|xorg-libxrandr|1.5.4|
|jpeg|9f|xorg-libxrender|0.9.12|
|**jsonschema**|**4.25.1 ⬆️ 4.26.0**|xorg-libxshmfence|1.3.3|
|jsonschema-specifications|2025.9.1|xorg-libxtst|1.2.5|
|**jupyter_client**|**8.9.1 ⬆️ 8.10.0**|xorg-libxxf86vm|1.1.6|
|jupyter_console|6.6.3|xorg-xorgproto|2024.1|
|jupyter_core|5.9.1|xyzservices|2026.3.0|
|jupyter_events|0.12.1|**xz**|**5.8.2 ⬆️ 5.8.4**|
|jupyter_server|2.20.0|yaml|0.2.5|
|jupyter_server_terminals|0.5.4|yapf|0.43.0|
|jupyterlab_pygments|0.3.0|**yarl**|**1.24.2 ⬆️ 1.25.1**|
|**jupyterlab_widgets**|**3.0.16 ⬆️ 3.0.17**|zeromq|4.3.5|
|keyring|25.7.0|zict|3.0.0|
|kiwisolver|1.5.0|**zipp**|**4.1.0 ⬆️ 4.1.2**|
|lazy-object-proxy|1.12.0|zlib|1.3.2|
|**lazy_loader**|**0.5 ⬆️ 0.6**|zlib-ng|2.0.7|
|lcms2|2.19|zstd|1.5.7|
|ld_impl_linux-64|2.44|adal|1.2.7|
|lerc|4.1.0|adlfs|2024.12.0|
|liac-arff|2.5.0|**aiohttp**|**3.14.3 ⬆️ 3.14.4**|
|libabseil|20260107.0|alembic|1.14.0|
|libasprintf|0.25.1|annotated-doc|0.0.5|
|libasprintf-devel|0.25.1|annotated-types|0.8.0|
|**libavif**|**1.3.0 ⬆️ 1.4.2**|**aplr**|**10.25.0 ⬆️ 10.27.0**|
|**libbrotlicommon**|**1.2.0 ⬆️ 1.2.1**|applicationinsights|0.11.10|
|**libbrotlidec**|**1.2.0 ⬆️ 1.2.1**|argcomplete|3.7.2|
|**libbrotlienc**|**1.2.0 ⬆️ 1.2.1**|**asgiref**|**3.12.1 ⬆️ 3.13.0**|
|libcups|2.4.19|**async-lru**|**2.3.0 ⬆️ 2.4.0**|
|libcurl|8.17.0|azure-ai-ml|1.28.1|
|libdeflate|1.22|azure-common|1.1.28|
|libdrm|2.4.134|azure-core|1.38.2|
|libedit|3.1.20230828|azure-core-tracing-opentelemetry|1.0.0b13|
|libegl|1.7.0|azure-datalake-store|0.0.53|
|libegl-devel|1.7.0|azure-graphrbac|0.61.2|
|libev|4.33|azure-identity|1.17.0|
|libevent|2.1.12|azure-mgmt-authorization|4.0.0|
|**libexpat**|**2.8.2 ⬆️ 2.10.0**|azure-mgmt-containerregistry|14.0.0|
|libffi|3.4.8|azure-mgmt-core|1.6.0|
|libgcc|15.2.0|azure-mgmt-keyvault|11.0.0|
|libgcc-ng|15.2.0|azure-mgmt-network|30.0.0|
|libgettextpo|0.25.1|azure-mgmt-resource|24.0.0|
|libgettextpo-devel|0.25.1|azure-mgmt-storage|24.0.0|
|libgfortran|15.2.0|**azure-monitor-opentelemetry**|**1.8.2 ⬆️ 1.8.12**|
|libgfortran-ng|15.2.0|**azure-monitor-opentelemetry-exporter**|**1.0.0b45 ⬆️ 1.0.0b59**|
|libgfortran5|15.2.0|azure-storage-blob|12.27.1|
|libgl|1.7.0|azure-storage-file-datalake|12.14.0|
|libgl-devel|1.7.0|azure-storage-file-share|12.26.0|
|libglib|2.88.3|azureml-core|1.61.0.post4|
|libglvnd|1.7.0|azureml-dataprep|5.4.5|
|libglx|1.7.0|azureml-dataprep-native|42.1.2|
|libglx-devel|1.7.0|azureml-dataprep-rslex|2.25.7|
|libgomp|15.2.0|azureml-mlflow|1.62.0.post5|
|libgrpc|1.78.0|azureml-synapse|0.0.1|
|libiconv|1.18|backports-tempfile|1.0|
|libidn2|2.3.8|backports-weakref|1.0.post1|
|libkrb5|1.22.2|blinker|1.9.0|
|libllvm22|22.1.2|**brotli**|**1.2.0 ⬆️ 1.2.1**|
|libnghttp2|1.67.1|cachetools|6.2.6|
|libnsl|2.0.0|cloudpickle|2.2.1|
|**libopenblas**|**0.3.31 ⬆️ 0.3.34**|colorama|0.4.6|
|libopengl|1.7.0|contextlib2|21.6.0|
|libopenjpeg|2.5.4|control-script|1.0.3|
|libopus|1.6.1|**dash**|**4.4.1 ⬆️ 4.5.0**|
|**libpciaccess**|**0.18 ⬆️ 0.19**|dash-cytoscape|1.0.2|
|libpng|1.6.56|**databricks-sdk**|**0.129.0 ⬆️ 0.160.0**|
|libpq|17.10|**datasets**|**4.4.1 ⬆️ 5.0.1**|
|libprotobuf|6.33.5|**dill**|**0.4.0 ⬆️ 0.4.1**|
|libre2-11|2025.11.05|**distlib**|**0.4.3 ⬆️ 0.4.4**|
|libsodium|1.0.21|**django**|**5.2.14 ⬆️ 5.2.17**|
|libspatialindex|2.1.0|**fastapi**|**0.141.1 ⬆️ 0.162.0**|
|libssh2|1.11.1|flask|3.1.3|
|libstdcxx|15.2.0|fluent-logger|0.10.0|
|libstdcxx-ng|15.2.0|**fqdn**|**1.5.1 ⬆️ 1.6.0**|
|libthrift|0.22.0|**fsspec**|**2025.10.0 ⬆️ 2026.6.0**|
|libtiff|4.7.1|**gevent**|**26.8.0 ⬆️ 26.9.0**|
|libtorch|2.11.0|gitdb|4.0.12|
|libunistring|1.4.2|**gitpython**|**3.1.59 ⬆️ 3.2.1**|
|libuuid|1.41.5|**google-auth**|**2.56.3 ⬆️ 2.62.1**|
|libuv|1.52.1|httpcore|1.0.9|
|libvpx|1.16.0|httpx|0.28.1|
|libwebp-base|1.6.0|**huggingface-hub**|**1.27.0 ⬆️ 1.33.0**|
|libxcb|1.17.0|humanfriendly|10.0|
|libxgboost|3.0.1|idna|3.16|
|libxkbcommon|1.9.1|imagecodecs|2024.9.22|
|libxkbfile|1.1.0|impulse-python-handler|1.5.214702911|
|libxml2|2.13.9|interpret|0.7.8|
|libxslt|1.1.43|interpret-core|0.7.8|
|libzlib|1.3.2|isoduration|20.11.0|
|lightgbm|4.6.0|itsdangerous|2.2.0|
|llvmlite|0.44.0|janus|2.0.0|
|locket|1.0.0|jmespath|1.1.0|
|lz4|4.4.5|joblib|1.5.3|
|lz4-c|1.9.4|**json5**|**0.15.0 ⬆️ 0.17.3**|
|lzo|2.10|**jsonpickle**|**4.1.2 ⬆️ 4.1.4**|
|**markdown**|**3.10.2 ⬆️ 3.10.3**|**jsonpointer**|**3.1.1 ⬆️ 3.8**|
|**markdown-it-py**|**4.0.0 ⬆️ 4.2.0**|**jupyter-builder**|**1.2.4**|
|markupsafe|3.0.3|jupyter-lsp|2.3.1|
|matplotlib|3.10.8|jupyter-ui-poll|1.1.0|
|matplotlib-base|3.10.8|**jupyterlab**|**4.5.10 ⬆️ 4.6.4**|
|matplotlib-inline|0.2.2|**jupyterlab-server**|**2.28.0 ⬆️ 2.28.1**|
|mccabe|0.7.0|knack|0.12.0|
|mdurl|0.1.2|lark|1.3.1|
|mesalib|25.1.5|library-metadata-cooker|3.5.0.1|
|**more-itertools**|**11.0.2 ⬆️ 11.2.1**|lmdb|2.2.0|
|mpc|1.3.1|lxml|6.1.0|
|mpfr|4.2.1|**mako**|**1.4.1 ⬆️ 1.4.3**|
|mpi|1.0|marshmallow|3.26.2|
|mpich|4.3.2|**mistune**|**3.3.0 ⬆️ 3.3.3**|
|mpmath|1.3.0|ml-dtypes|0.5.4|
|**msal**|**2026.06.01 ⬆️ 2026.09.01**|mlflow-skinny|3.9.0|
|**msal-extensions**|**2026.06.01 ⬆️ 2026.09.01**|mltable|1.6.3|
|**msgpack-python**|**1.2.1 ⬆️ 1.2.4**|msrest|0.7.1|
|multipledispatch|1.0.0|msrestazure|0.6.4.post1|
|mypy_extensions|1.1.0|**multidict**|**6.7.1 ⬆️ 6.9.1**|
|mysql-common|9.3.0|**multiprocess**|**0.70.18 ⬆️ 0.70.19**|
|mysql-libs|9.3.0|mypy|1.4.1|
|narwhals|2.23.0|ndg-httpsclient|0.5.1|
|nbclassic|1.3.3|**notebook**|**7.5.6 ⬆️ 7.6.3**|
|nbclient|0.11.0|**notebookutils**|**1.1.12.35.20251214.2 ⬆️ 1.1.12.35.20261030.2**|
|**nbconvert-core**|**7.17.1 ⬆️ 7.17.2**|**oauthlib**|**3.3.1 ⬆️ 4.0.1**|
|nbformat|5.10.4|onnx|1.21.0|
|**ncurses**|**6.5 ⬆️ 6.6**|**opentelemetry-api**|**1.44.0 ⬆️ 1.45.2**|
|nest-asyncio|1.6.0|**opentelemetry-instrumentation**|**0.65b0 ⬆️ 0.66b2**|
|networkx|3.6.1|**opentelemetry-instrumentation-asgi**|**0.65b0 ⬆️ 0.66b2**|
|**nltk**|**3.10.0 ⬆️ 3.10.4**|**opentelemetry-instrumentation-dbapi**|**0.65b0 ⬆️ 0.66b2**|
|nomkl|3.0|**opentelemetry-instrumentation-django**|**0.65b0 ⬆️ 0.66b2**|
|notebook-shim|0.2.4|**opentelemetry-instrumentation-fastapi**|**0.65b0 ⬆️ 0.66b2**|
|nspr|4.39|**opentelemetry-instrumentation-flask**|**0.65b0 ⬆️ 0.66b2**|
|**nss**|**3.125 ⬆️ 3.132**|**opentelemetry-instrumentation-httpx**|**0.66b2**|
|numba|0.61.2|**opentelemetry-instrumentation-logging**|**0.66b2**|
|numexpr|2.11.0|**opentelemetry-instrumentation-psycopg2**|**0.65b0 ⬆️ 0.66b2**|
|numpy|1.26.4|**opentelemetry-instrumentation-requests**|**0.65b0 ⬆️ 0.66b2**|
|numpy-base|1.26.4|**opentelemetry-instrumentation-urllib**|**0.65b0 ⬆️ 0.66b2**|
|olefile|0.46|**opentelemetry-instrumentation-urllib3**|**0.65b0 ⬆️ 0.66b2**|
|openldap|2.6.12|**opentelemetry-instrumentation-wsgi**|**0.65b0 ⬆️ 0.66b2**|
|openpyxl|3.1.5|**opentelemetry-proto**|**1.44.0 ⬆️ 1.45.2**|
|**openssl**|**3.5.7 ⬆️ 3.5.9**|**opentelemetry-resource-detector-azure**|**0.1.5 ⬆️ 0.3.0**|
|optree|0.19.1|**opentelemetry-sdk**|**1.44.0 ⬆️ 1.45.2**|
|orc|2.2.0|**opentelemetry-semantic-conventions**|**0.65b0 ⬆️ 0.66b2**|
|overrides|7.7.0|**opentelemetry-util-http**|**0.65b0 ⬆️ 0.66b2**|
|pandas|2.3.3|packaging|25.0|
|pandasql|0.7.3|paramiko|3.5.1|
|pandoc|3.8|pathspec|0.12.1|
|pandocfilters|1.5.1|**pillow**|**12.3.0 ⬆️ 13.0.0**|
|parso|0.8.7|**pkginfo**|**1.12.1.2 ⬆️ 2.0**|
|partd|1.4.2|powerbiclient|3.1.1|
|patsy|1.0.2|protobuf|6.33.5|
|pcre2|10.46|py4j|0.10.9.7|
|pexpect|4.9.0|pyasn1-modules|0.4.2|
|pickleshare|0.7.5|**pydantic**|**2.13.4 ⬆️ 2.14.2**|
|pip|26.1.2|**pydantic-core**|**2.46.4 ⬆️ 2.50.2**|
|pixman|0.46.4|**pydash**|**8.0.6 ⬆️ 8.1.0**|
|**platformdirs**|**4.11.0 ⬆️ 4.14.4**|pyopenssl|26.0.0|
|plotly|6.0.1|pyperclip|1.9.0|
|**pluggy**|**1.6.0 ⬆️ 1.7.0**|pyspark|3.5.1.5.4.20240407|
|portalocker|4.1.0|**python-discovery**|**1.5.2 ⬆️ 1.9.2**|
|prettytable|3.5.0|**python-dotenv**|**1.2.2 ⬆️ 1.2.4**|
|**prometheus_client**|**0.24.1 ⬆️ 0.26.0**|retrying|1.4.2|
|prompt-toolkit|3.0.53|rfc3987-syntax|1.1.0|
|prompt_toolkit|3.0.53|**safetensors**|**0.7.0 ⬆️ 0.8.0**|
|propcache|0.5.2|salib|1.5.1|
|psutil|7.2.2|smmap|5.0.3|
|pthread-stubs|0.3|spark-mssql-connector-synapse35|1.1.0|
|ptyprocess|0.7.0|sqlanalyticsconnectorpy|1.0.1|
|**pure_eval**|**0.2.3 ⬆️ 0.2.4**|**sqlparse**|**0.5.5 ⬆️ 0.6.0**|
|py-cpuinfo|9.0.0|starlette|1.3.1|
|py-xgboost|3.0.1|strictyaml|1.7.3|
|pyarrow|23.0.1|synapseml-cognitive|1.0.10.dev1|
|**pyasn1**|**0.6.4 ⬆️ 0.6.5**|synapseml-core|1.0.10.dev1|
|pybind11-abi|4|synapseml-deep-learning|1.0.10.dev1|
|**pycares**|**4.10.0 ⬆️ 5.0.1**|synapseml-internal|1.0.10.1.dev1|
|pycodestyle|2.14.0|synapseml-lightgbm|1.0.10.dev1|
|**pycparser**|**3.0 ⬆️ 3.12**|synapseml-opencv|1.0.10.dev1|
|pyerfa|2.0.1.5|synapseml-vw|1.0.10.dev1|
|pyflakes|3.4.0|tabulate|0.10.0|
|**pygments**|**2.20.0 ⬆️ 2.21.0**|**tokenizers**|**0.22.2 ⬆️ 0.23.3**|
|**pyjwt**|**2.13.0 ⬆️ 2.15.1**|**transformers**|**5.6.2 ⬆️ 5.17.0**|
|pynacl|1.6.2|**typer**|**0.27.1 ⬆️ 0.27.3**|
|pyodbc|5.3.0|typing-inspection|0.4.4|
|**pyparsing**|**3.3.2 ⬆️ 3.3.3**|ujson|5.12.1|
|pyqt|6.11.0|uri-template|1.3.0|
|pyqt6-sip|13.11.1|**uvicorn**|**0.52.3 ⬆️ 0.54.0**|
|pyrsistent|0.20.0|**virtualenv**|**21.2.0 ⬆️ 21.14.5**|
|pysocks|1.7.1|webcolors|25.10.0|
|pytables|3.10.2|**werkzeug**|**3.1.8 ⬆️ 3.1.9**|
|pytest|9.0.3|**xxhash**|**0.8.0 ⬆️ 4.0.2**|
|python|3.11.15|zope-event|6.2|
|python-dateutil|2.9.0post0|**zope-interface**|**8.5 ⬆️ 8.7**|

# Java and Scala Libraries
|Name|Version|Name|Version|
|-----|-----|-----|-----|
|HikariCP|2.5.1|junit-jupiter-params|5.5.2|
|JLargeArrays|1.5|junit-platform-commons|1.5.2|
|JTransforms|3.1|junit-platform-engine|1.5.2|
|RoaringBitmap|0.9.45|juniversalchardet|2.4.0|
|ST4|4.0.4|kafka-clients|3.4.1|
|**SparkCustomEvents**|**3.5.0-1.0.11 ⬆️ 3.5.0-1.0.19**|kryo-shaded|4.0.2|
|TokenLibrary-assembly|4.3.8|**kusto-spark**|**3.0_2.12-5.3.4 ⬆️ 3.0_2.12-5.3.6**|
|VegasConnector|3.5.10|lapack|3.0.3|
|activation|1.1.1|leveldbjni-all|1.8|
|aircompressor|2.0.3|libfb303|0.9.3|
|algebra|2.12-2.0.1|libthrift|0.12.0|
|aliyun-java-sdk-core|4.5.10|lightgbmlib|3.3.510|
|aliyun-java-sdk-kms|2.11.0|log4j|1.2-api-2.20.0|
|aliyun-java-sdk-ram|3.1.0|log4j-api|2.20.0|
|aliyun-sdk-oss|3.13.0|log4j-core|2.20.0|
|annotations|17.0.0|log4j-slf4j2-impl|2.20.0|
|antlr-runtime|3.5.2|lz4-java|1.8.0|
|antlr4-runtime|4.9.3|mdsdclientdynamic|2.0|
|aopalliance-repackaged|2.6.1|metrics-core|4.2.19|
|apiguardian-api|1.1.0|metrics-graphite|4.2.19|
|arpack|3.0.3|metrics-healthchecks|4.2.9|
|arpack_combined_all|0.1|metrics-jmx|4.2.19|
|arrow-format|12.0.1|metrics-json|4.2.19|
|arrow-memory-core|12.0.1|metrics-jvm|4.2.19|
|arrow-memory-unsafe|12.0.1|metrics-servlet|4.2.10|
|arrow-vector|12.0.1|metrics-servlets|4.2.10|
|audience-annotations|0.5.0|metrics4-scala|2.12-4.2.9|
|avro|1.11.4|microsoft-catalog-metastore-client|1.1.21|
|avro-ipc|1.11.4|microsoft-log4j-etwappender|1.0|
|avro-mapred|1.11.4|minlog|1.3.0|
|aws-java-sdk-bundle|1.12.262|mlflow-spark|2.12-2.11.3|
|azure-core|1.55.2|mysql-connector-java|8.0.18|
|azure-core-http-netty|1.14.1|**netty-all**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|**azure-cosmos-analytics-spark**|**2.2.12 ⬆️ 2.2.14**|**netty-buffer**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-data-lake-store-sdk|2.3.9|**netty-codec**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-eventhubs|3.3.0|netty-codec-dns|4.1.101.Final|
|azure-eventhubs-spark|2.12-2.3.22|**netty-codec-http**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-json|1.4.0|**netty-codec-http2**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-keyvault-core|1.0.0|**netty-codec-socks**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-storage|7.0.1|**netty-common**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-storage-blob|12.25.3|**netty-handler**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-storage-common|12.24.3|**netty-handler-proxy**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-storage-internal-avro|12.10.3|**netty-resolver**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|azure-synapse-ml-pandas|2.12-0.1.1|netty-resolver-dns|4.1.101.Final|
|azure-xml|1.2.0|netty-resolver-dns-classes-macos|4.1.101.Final|
|blas|3.0.3|netty-resolver-dns-native-macos|4.1.101.Final-osx-x86_64|
|bonecp|0.8.0.RELEASE|netty-tcnative-boringssl-static|2.0.62.Final-linux-aarch_64|
|breeze|2.12-2.1.0|netty-tcnative-boringssl-static|2.0.62.Final-linux-x86_64|
|breeze-macros|2.12-2.1.0|netty-tcnative-boringssl-static|2.0.62.Final-osx-aarch_64|
|cats-kernel|2.12-2.1.1|netty-tcnative-boringssl-static|2.0.62.Final-osx-x86_64|
|chill|2.12-0.10.0|netty-tcnative-boringssl-static|2.0.62.Final-windows-x86_64|
|chill-java|0.10.0|netty-tcnative-boringssl-static|2.0.62.Final|
|client-sdk|1.24.1|netty-tcnative-classes|2.0.62.Final|
|commons-cli|1.5.0|**netty-transport**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|commons-codec|1.16.1|**netty-transport-classes-epoll**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|commons-collections|3.2.2|**netty-transport-classes-kqueue**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|commons-collections4|4.4|**netty-transport-native-epoll**|**4.1.124.Final-linux-aarch_64 ⬆️ 4.1.133.Final-linux-aarch_64**|
|commons-compiler|3.1.9|**netty-transport-native-epoll**|**4.1.124.Final-linux-aarch_64 ⬆️ 4.1.133.Final-linux-riscv64**|
|commons-compress|1.23.0|**netty-transport-native-epoll**|**4.1.124.Final-linux-aarch_64 ⬆️ 4.1.133.Final-linux-x86_64**|
|commons-crypto|1.1.0|**netty-transport-native-kqueue**|**4.1.124.Final-osx-aarch_64 ⬆️ 4.1.133.Final-osx-aarch_64**|
|commons-dbcp|1.4|**netty-transport-native-kqueue**|**4.1.124.Final-osx-aarch_64 ⬆️ 4.1.133.Final-osx-x86_64**|
|commons-io|2.11.0|**netty-transport-native-unix-common**|**4.1.124.Final ⬆️ 4.1.133.Final**|
|commons-io|2.18.0|**notebook-utils**|**1.1.12-spark35-20251214.2 ⬆️ 1.1.12-spark35-20261030.2**|
|commons-lang|2.6|objenesis|3.3|
|commons-lang3|3.12.0|onnx-protobuf|2.12-0.9.3|
|commons-logging|1.1.3|onnxruntime_gpu|1.8.1|
|commons-math3|3.6.1|opencsv|2.3|
|commons-pool|1.5.4|opencv|3.2.0-1|
|commons-pool2|2.11.1|openlineage-spark|04242025|
|commons-text|1.10.0|opentest4j|1.2.0|
|compress-lzf|1.1.2|opentracing-api|0.33.0|
|curator-client|2.13.0|opentracing-noop|0.33.0|
|curator-framework|2.13.0|opentracing-util|0.33.0|
|curator-recipes|2.13.0|orc-core|1.9.5-shaded-protobuf|
|datanucleus-api-jdo|4.2.4|orc-mapreduce|1.9.5-shaded-protobuf|
|datanucleus-core|4.1.17|orc-shims|1.9.5|
|datanucleus-rdbms|4.1.19|oro|2.0.8|
|datasketches-java|3.3.0|osgi-resource-locator|1.0.3|
|datasketches-memory|2.1.0|paranamer|2.8|
|delta-kernel-api|3.2.1.20260423.5|parquet-column|1.13.1|
|delta-kernel-defaults|3.2.1.20260423.5|parquet-common|1.13.1|
|delta-spark|2.12-3.2.1.20260423.5|parquet-encoding|1.13.1|
|delta-storage|3.2.1.20260423.5|parquet-format-structures|1.13.1|
|derby|10.14.2.0|**parquet-hadoop-ms**|**3.5.5.5.4.20260525.220431154 ⬆️ 3.5.5.5.4.20260912.235665445**|
|dropwizard-metrics-hadoop-metrics2-reporter|0.1.2|parquet-jackson|1.13.1|
|flatbuffers-java|1.12.0|pickle|1.3|
|fluent-logger|0.3.4-jar-with-dependencies-provided|postgresql|42.2.9|
|gcs-connector-hadoop3|2.2.14-shaded|profiler|1.1.1|
|genesis-client|2.12-0.33.1-jar-with-dependencies|proton-j|0.33.8|
|gluten-velox-bundle-spark|2.12-mariner_2.0_x86_64-1.3.0-20250423.2|py4j|0.10.9.7|
|gson|2.8.9|qpid-proton-j-extensions|1.2.4|
|guava|14.0.1|reactive-streams|1.0.4|
|**hadoop-aliyun**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|reactor-core|3.4.41|
|**hadoop-annotations**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|reactor-netty-core|1.0.40|
|**hadoop-aws**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|reactor-netty-http|1.0.40|
|**hadoop-azure**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|rocksdbjni|8.3.2|
|**hadoop-azure-datalake**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|scala-collection-compat|2.12-2.7.0|
|hadoop-azureml|1.0-fs|scala-compiler|2.12.18|
|**hadoop-client-api**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|scala-java8-compat|2.12-0.9.0|
|**hadoop-client-runtime**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|scala-library|2.12.18|
|**hadoop-cloud-storage**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|scala-parser-combinators|2.12-2.3.0|
|**hadoop-openstack**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|scala-reflect|2.12.18|
|hadoop-shaded-guava|1.1.1|scala-xml|2.12-2.1.0|
|**hadoop-yarn-server-web-proxy**|**3.3.4.5.4.20260525.220431154 ⬆️ 3.3.4.5.4.20260912.235665445**|scalactic|2.12-3.2.14|
|**hdinsight-spark-metrics**|**3.5.0-1.0.11 ⬆️ 3.5.0-1.0.19**|scalatra|2.12-3.0.0-M1|
|hive-common|2.3.9|scalatra-common|2.12-3.0.0-M1|
|hive-exec|2.3.9-core|scalatra-metrics|2.12-3.0.0-M1|
|hive-llap-common|2.3.9|shims|0.9.45|
|hive-metastore|2.3.9|slf4j-api|2.0.7|
|hive-serde|2.3.9|snappy-java|1.1.10.5|
|hive-shims|0.23-2.3.9|spark|3.5-advisor-core_2.12-1.0.18|
|hive-shims|2.3.9|spark|3.5-rpc-history-server-app-listener_2.12-1.0.0|
|hive-shims-common|2.3.9|spark|3.5-rpc-history-server-core_2.12-1.0.0|
|hive-shims-scheduler|2.3.9|spark-avro|2.12-3.5.0|
|hive-storage-api|2.8.1|**spark-avro**|**2.12-3.5.0 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|hk2-api|2.6.1|**spark-catalyst**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|hk2-locator|2.6.1|**spark-common-utils**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|hk2-utils|2.6.1|**spark-core**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|httpclient|4.5.14|**spark-enhancement**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|httpclient5|5.1.3|spark-enhancementui|2.12-3.3.0|
|httpcore|4.4.16|**spark-graphx**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|httpmime|4.5.13|**spark-hadoop-cloud**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|httpmime|4.5.14|**spark-hive**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|impulse-core_spark|2.12-1.5.214702911|spark-jobinsight|2.12-1.0.0-spark3.5|
|impulse-exception_java11|2.12-1.5.214702911|**spark-kusto-synapse-connector**|**3.5_2.12-1.5.7 ⬆️ 3.5_2.12-1.5.8**|
|impulse-telemetry-common|2.12-1.5.214702911|**spark-kvstore**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|impulse-telemetry-mds_spark|2.12-1.5.214702911|**spark-launcher**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|impulse-telemetry-pulse_spark|2.12-1.5.214702911|spark-lighter-contract|2.12-2.1.0_spark-3.5.1_20240717.4|
|ini4j|0.5.4|spark-lighter-core|2.12-2.0.11_spark-3.5.1_20240717.4|
|isolation-forest|3.5.0_2.12-3.0.5|**spark-microsoft-tools**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|istack-commons-runtime|3.0.8|**spark-mllib**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|ivy|2.5.1|**spark-mllib-local**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-annotations|2.15.2|spark-mssql-connector-synapse35|1.8.1|
|jackson-core|2.15.2|**spark-network-common**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-core-asl|1.9.13|**spark-network-shuffle**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-databind|2.15.2|**spark-onesecurity-client**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-dataformat-cbor|2.15.2|**spark-onesecurity-common**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-dataformat-xml|2.12.7|**spark-onesecurity-server**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-datatype-jsr310|2.15.2|**spark-repl**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-mapper-asl|1.9.13|**spark-sketch**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-module-jaxb-annotations|2.15.2|**spark-sql**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jackson-module-scala|2.12-2.15.2|**spark-sql-api**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.activation-api|1.2.2|**spark-sql-kafka**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.annotation-api|1.3.5|**spark-streaming**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.inject|2.6.1|**spark-streaming-kafka**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.servlet-api|4.0.3|**spark-tags**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.validation-api|2.0.2|**spark-token-provider-kafka**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.ws.rs-api|2.1.6|**spark-unsafe**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|jakarta.xml.bind-api|2.3.2|spark-xml|2.12-0.17.0|
|janino|3.1.9|**spark-yarn**|**2.12-3.5.5.5.4.20260525.220431154 ⬆️ 2.12-3.5.5.5.4.20260912.235665445**|
|javassist|3.29.2-GA|**spark_diagnostic_cli**|**2.3.0_spark-3.5.1_20260518.8-shaded ⬆️ 2.3.1_spark-3.5.1_20260829.5-shaded**|
|javatuples|1.2|sparklyr-connector|3.5.1-1.0.0267535|
|javax.jdo|3.2.0-m3|sparknativeparquetwriter|2.12-0.40.0|
|javolution|5.5.1|spire|2.12-0.17.0|
|jaxb-api|2.2.11|spire-macros|2.12-0.17.0|
|jaxb-runtime|2.3.2|spire-platform|2.12-0.17.0|
|jcl-over-slf4j|2.0.7|spire-util|2.12-0.17.0|
|jdo-api|3.0.1|spray-json|2.12-1.3.5|
|jdom2|2.0.6|stax-api|1.0.1|
|jersey-client|2.40|stax2-api|4.2.1|
|jersey-common|2.40|stream|2.9.6|
|jersey-container-servlet|2.40|**structuredstream**|**2.12-2.4.2 ⬆️ 2.12-2.4.3**|
|jersey-container-servlet-core|2.40|**structuredstreamforspark**|**2.12-2.4.2 ⬆️ 2.12-2.4.3**|
|jersey-hk2|2.40|synapseml-cognitive|2.12-1.0.10-spark3.5|
|jersey-server|2.40|synapseml-core|2.12-1.0.10-spark3.5|
|jettison|1.1|synapseml-deep-learning|2.12-1.0.10-spark3.5|
|jetty-util|9.4.57.v20241219|synapseml-internal|2.12-1.0.10.1-spark3.5|
|jetty-util-ajax|9.4.57.v20241219|synapseml-lightgbm|2.12-1.0.10-spark3.5|
|jline|2.14.6|synapseml-opencv|2.12-1.0.10-spark3.5|
|joda-time|2.12.5|synapseml-vw|2.12-1.0.10-spark3.5|
|jodd-core|3.5.2|**synfs**|**1.1.12-spark35-20251214.2 ⬆️ 1.1.12-spark35-20261030.2**|
|jsch|0.1.54|threeten-extra|1.7.1|
|json|1.8|tink|1.9.0|
|json|20231013|transaction-api|1.1|
|json-simple|1.1.1|transform-token-provider-utils|0.0.0|
|json-simple|1.1|trident-core|1.2.23|
|json4s-ast|2.12-3.7.0-M11|tridenttokenlibrary-assembly|1.9.10|
|json4s-core|2.12-3.7.0-M11|univocity-parsers|2.9.1|
|json4s-jackson|2.12-3.7.0-M11|vw-jni|9.3.0|
|json4s-scalap|2.12-3.7.0-M11|wildfly-openssl|2.1.4.Final|
|jsr305|3.0.0|woodstox-core|6.2.4|
|jta|1.1|xbean-asm9-shaded|4.23|
|jul-to-slf4j|2.0.7|xz|1.9|
|junit-jupiter|5.5.2|**zookeeper**|**3.6.3.5.4.20260525.220431154 ⬆️ 3.6.3.5.4.20260912.235665445**|
|junit-jupiter-api|5.5.2|**zookeeper-jute**|**3.6.3.5.4.20260525.220431154 ⬆️ 3.6.3.5.4.20260912.235665445**|
|junit-jupiter-engine|5.5.2|zstd-jni|1.5.5-4|

# R Libraries
|Name|Version|Name|Version|
|-----|-----|-----|-----|
|DBI|1.3.0|lobstr|1.2.0|
|DiceDesign|1.10|lubridate|1.9.5|
|GPfit|1.0-9|magrittr|2.0.4|
|KernSmooth|2.23-26|maps|3.4.3|
|MASS|7.3-65|markdown|2.0|
|Matrix|1.7-5|memoise|2.0.1|
|ModelMetrics|1.2.2.2|methods|4.4.1|
|R.methodsS3|1.8.2|mgcv|1.9-4|
|R.oo|1.27.1|mime|0.13|
|R.utils|2.13.0|miniUI|0.1.2|
|R6|2.6.1|modeldata|1.5.1|
|R6P|0.4.0|modelenv|0.2.0|
|RColorBrewer|1.1-3|modelr|0.1.11|
|RODBC|1.3-25|munsell|0.5.1|
|Rcpp|1.1.1|nlme|3.1-169|
|SQUAREM|2026.1|nnet|7.3-20|
|TTR|0.24.4|**notebookutils**|**1.1.12.35.20251214.2 ⬆️ 1.1.12.35.20261030.2**|
|V8|8.0.1|numDeriv|2016.8-1.1|
|XML|3.99-0.17|openssl|2.3.5|
|arrow|18.1.0|otel|0.2.0|
|askpass|1.2.1|pROC|1.19.0.1|
|assertthat|0.2.1|parallel|4.4.1|
|backports|1.5.1|parallelly|1.46.1|
|base|4.4.1|parsnip|1.4.1|
|base64enc|0.1-6|patchwork|1.3.2|
|bigD|0.3.1|pillar|1.11.1|
|bit|4.6.0|pkgbuild|1.4.8|
|bit64|4.6.0-1|pkgconfig|2.0.3|
|bitops|1.0-9|pkgdown|2.2.0|
|blob|1.3.0|pkgload|1.5.1|
|brew|1.0-10|plotly|4.10.4|
|brio|1.1.5|plyr|1.8.9|
|broom|1.0.12|praise|1.0.0|
|bslib|0.10.0|prettyunits|1.2.0|
|cachem|1.1.0|processx|3.8.7|
|callr|3.7.6|prodlim|2026.03.11|
|cards|0.7.1|profvis|0.4.0|
|caret|6.0-94|progress|1.2.3|
|cellranger|1.1.0|progressr|0.19.0|
|class|7.3-23|promises|1.5.0|
|classInt|0.4-11|proxy|0.4-29|
|cli|3.6.5|pryr|0.1.6|
|clipr|0.8.0|ps|1.9.2|
|clock|0.7.4|purrr|1.2.1|
|codetools|0.2-20|quantmod|0.4.28|
|collections|0.3.12|ragg|1.5.0|
|colorspace|2.1-2|rappdirs|0.3.4|
|commonmark|2.0.0|rbokeh|0.5.2|
|compiler|4.4.1|rcmdcheck|1.4.0|
|config|0.3.2|reactR|0.6.1|
|conflicted|1.2.0|reactable|0.4.5|
|coro|1.1.0|readr|2.2.0|
|cpp11|0.5.3|readxl|1.4.5|
|crayon|1.5.3|recipes|1.3.2|
|credentials|2.0.3|rematch|2.0.0|
|crosstalk|1.2.2|rematch2|2.1.2|
|crul|1.6.0|remotes|2.5.0|
|curl|7.0.0|reprex|2.1.1|
|data.table|1.17.8|reshape2|1.4.5|
|datasets|4.4.1|rjson|0.2.23|
|dbplyr|2.5.0|rlang|1.1.7|
|desc|1.4.3|rlist|0.4.6.2|
|devtools|2.4.5|rmarkdown|2.29|
|diagram|1.6.5|roxygen2|7.3.3|
|dials|1.4.2|rpart|4.1.27|
|diffobj|0.3.6|rprojroot|2.1.1|
|digest|0.6.39|rsample|1.3.2|
|downlit|0.4.5|rstudioapi|0.18.0|
|dplyr|1.2.1|rversions|3.0.0|
|dtplyr|1.3.3|rvest|1.0.5|
|e1071|1.7-17|s2|1.1.7|
|ellipsis|0.3.2|safetensors|0.1.2|
|evaluate|1.0.5|sass|0.4.10|
|fansi|1.0.7|scales|1.4.0|
|farver|2.1.2|selectr|0.5-1|
|fastmap|1.2.0|sessioninfo|1.2.3|
|fontawesome|0.5.3|sf|1.0-16|
|forcats|1.0.1|sfd|0.1.0|
|foreach|1.5.2|shape|1.4.6.1|
|fs|1.6.7|shiny|1.13.0|
|furrr|0.4.0|slider|0.3.3|
|future|1.70.0|sourcetools|0.1.7-2|
|future.apply|1.20.2|sparklyr|1.8.6|
|gargle|1.6.1|sparsevctrs|0.3.5|
|generics|0.1.4|splines|4.4.1|
|gert|2.1.4|stats|4.4.1|
|ggplot2|3.5.1|stats4|4.4.1|
|gh|1.5.0|stringi|1.8.7|
|gistr|0.9.0|stringr|1.6.0|
|gitcreds|0.1.2|survival|3.8-6|
|globals|0.19.1|sys|3.4.3|
|glue|1.8.0|systemfonts|1.3.2|
|googledrive|2.1.2|tailor|0.1.0|
|googlesheets4|1.1.2|tcltk|4.4.1|
|gower|1.0.2|testthat|3.3.2|
|grDevices|4.4.1|textshaping|1.0.1|
|graphics|4.4.1|tibble|3.3.1|
|grid|4.4.1|tidymodels|1.3.0|
|gsl|2.1-8|tidyr|1.3.2|
|gt|0.11.1|tidyselect|1.2.1|
|gtable|0.3.6|tidyverse|2.0.0|
|gtsummary|2.1.0|timeDate|4052.112|
|hardhat|1.4.2|timechange|0.4.0|
|haven|2.5.5|tinytex|0.59|
|hexbin|1.28.5|tools|4.4.1|
|highcharter|0.9.4|torch|0.14.2|
|highr|0.12|triebeard|0.4.1|
|hms|1.1.4|tune|2.0.1|
|htmltools|0.5.9|tzdb|0.5.0|
|htmlwidgets|1.6.4|units|1.0-1|
|httpcode|0.3.0|urlchecker|1.0.1|
|httpuv|1.6.17|urltools|1.7.3.1|
|httr|1.4.8|usethis|3.2.1|
|httr2|1.2.2|utf8|1.2.6|
|ids|1.0.1|utils|4.4.1|
|igraph|2.1.4|uuid|1.2-2|
|infer|1.1.0|vctrs|0.7.2|
|ini|0.3.1|viridisLite|0.4.3|
|ipred|0.9-15|vroom|1.7.1|
|isoband|0.3.0|waldo|0.6.2|
|iterators|1.0.14|warp|0.2.3|
|jose|1.2.1|whisker|0.4.1|
|jquerylib|0.1.4|withr|3.0.2|
|jsonlite|2.0.0|wk|0.9.5|
|juicyjuice|0.1.0|workflows|1.3.0|
|knitr|1.51|workflowsets|1.1.1|
|labeling|0.4.3|xfun|0.57|
|later|1.4.8|xgboost|2.1.4.1|
|lattice|0.22-9|xml2|1.4.0|
|lava|1.8.2|xopen|1.0.1|
|lazyeval|0.2.2|xtable|1.8-8|
|lhs|1.2.1|xts|0.14.2|
|lifecycle|1.0.5|yaml|2.3.12|
|lightgbm|4.6.0|yardstick|1.3.2|
|listenv|0.10.1|zip|2.3.3|
|litedown|0.9|zoo|1.8-15|

