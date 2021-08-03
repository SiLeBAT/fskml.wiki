# Builds
fskml has different builds or jobs using GitHub actions that are found at `.github/workflows`:
- Regular build
- Test build
- Release build

## Authentication
Because fskml has a dependency to pmfml and the GitHub packages are not fully public yet but require GitHub authentication it is necessary to keep GitHub credentials that will be used in the builds. These credentials are kept and imported from `settings.xml`.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <!-- GitHub credentials stored as secrets in the project. These
    variables are defined in the GitHub workflow -->
    <servers>
        <server>
            <id>github_fskml</id>
            <username>${env.USERNAME}</username>
            <password>${env.PASSWORD}</password>
        </server>
        <server>
            <id>github_pmfml</id>
            <username>${env.USERNAME}</username>
            <password>${env.PASSWORD}</password>
        </server>
    </servers>
</settings>
```

The credentials in `settings.xml` are taken from the environment variables *USERNAME* and *PASSWORD* that are defined in the builds (see builds below). These credentials are used for two Maven repositories with ids *github_fskml* and *github_pmfml*. The pmfml repository is used for retrieving the pmfml dependency and fskml is used to publish the fskml releases.

### Why separated maven repositories
Unlike most Maven repositories the GitHub packages create a single Maven repository per repository.

## Regular build
This is a regular Maven build running on JDK 8 and triggered for every commit in every branch. Maven dependencies are cached. This build is defined by the job build in the action `.github/workflows/basic.yml`.

```YAML
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up JDK 1.8
        uses: actions/setup-java@v1
        with:
          java-version: 1.8
      - name: Cache local Maven repository
        uses: actions/cache@v2
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-maven-
      - name: Build with Maven
        env:
          USENAME: ${{github.actor}}
          PASSWORD: ${{ secrets.TOKEN }}
        run: mvn --batch-mode verify --settings settings.xml
```

The credentials in this build are the *github.actor* that is the username of the user that made the commit and a token stored as secret but could be replaced with *env.GITHUB_TOKEN*.