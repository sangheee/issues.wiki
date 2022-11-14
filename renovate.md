# renovate 와 함께 dependencies update 자동화를💃

> Each software dependency is a risk.
> Every dependency, while solving an issue for you, will also bring new risks to your software.

- Security issues
    - the recent [Log4Shell](https://en.wikipedia.org/wiki/Log4Shell), [Supply chain attacks](https://blog.sonatype.com/npm-project-used-by-millions-hijacked-in-supply-chain-attack), [an expiring SSL Certificate](https://www.webnic.cc/root-ssl-certificate-expiry-and-what-happens-next-for-brands/)
- Bugs caused by your dependencies.
---

### [swissquote bank 이야기](https://docs.renovatebot.com/user-stories/swissquote/)
- swissquote에는 세 가지 유형의 dependencies upgrade 유형이 있었다.  
나는 어떤 유형이었나...1번이었던 것 같기도...양심콕콕..
  1. **Critical fixes only**
      - update dependencies that have a CVE(Common Vulnerabilities and Exposures, 공통 취약성 및 노출) attached
      -  This approach, while it mostly works, can be very risky.
      프로젝트를 오랫동안 건드리지 않았다면 취약점에 따라 업데이트해야 할 종속 항목의 수가 많을 수 있으며 업데이트 시간이 크게 늘어날 수 있다.
  2. **Opportunistic**
      -  boy scout rule, leave the project with more up-to-date dependencies than you found it
  3. **Update your dependencies regularly**; manually or with a tool

- How many times did you create a project and never upgrade its dependencies?
- 새로운 version으로의 upgrade는 supply chain attack을 야기할 수도 있는데 그럼에도 불구하고 version upgrade를 해야할까?  
dependencies 최신화가 불필요하다고 생각하는 사람들을 위한 실전 예시들 - https://docs.renovatebot.com/user-stories/swissquote/#i-dont-feel-like-upgrading-what-if  
  => 요약하자면, dependencies update 부채의 빚이 눈덩이처럼 불어 덮칠 수 있다는 것!   

## What is renovate? 
https://www.mend.io/free-developer-tools/renovate/

- Auto dependency update tool, Multi-platform and multi-language
- > The awesome thing with Renovate is that **it’s very configurable, and this configuration can be shared.**
<details>
<summary>[Who Uses Renovate?](https://github.com/renovatebot/renovate#who-uses-renovate)</summary>

  - <img width="323" alt="image" src="https://user-images.githubusercontent.com/29528531/201463145-f604d0ff-0ff8-4c4c-8716-e5b4694cceba.png">
  - https://github.com/marketplace/renovate
  - <img width="323" alt="image" src="https://user-images.githubusercontent.com/29528531/201466165-7564f6d0-a538-4f2b-8f70-3e6c5dca9798.png">

</details>


## Two ways to run Renovate
1. Self-hosted Renovate
      - [Self-Hosting Examples](https://docs.renovatebot.com/examples/self-hosting/)
      - [GitHub Action](https://docs.renovatebot.com/getting-started/running/#github-action)
2. Someone else is hosting renovate, and you install/configure it for the repositories you choose
      - GitHub App https://github.com/apps/renovate, https://docs.renovatebot.com/getting-started/installing-onboarding/
      - onboarding example   
          <img width="434" alt="image" src="https://user-images.githubusercontent.com/29528531/201519852-7fbfc4ef-c93f-45d2-b900-98fc5119b450.png">
        ```json
        {
          "$schema": "https://docs.renovatebot.com/renovate-schema.json",
          "extends": [
            "config:base"
          ]
        }
        ```

## How does renovate works
Renovate will:

- **Look for configuration options** in a configuration file (e.g. `renovate.json`) and in each `package.json` file
- **Find and process all package files** (e.g. `package.json`, `composer.json`, `Dockerfile`, etc) in each repository
- Use separate branches/PR for each dependency
- Use separate branches for each _major_ version of each dependency
- Pin devDependencies to a single version, rather than use ranges
- Pin dependencies to a single version if it appears not to be a library
- Update `yarn.lock` or `package-lock.json` files, if found
- **Create Pull Requests immediately after branch creation**

## What's different between dependabot
### In my opinion...
![image](https://user-images.githubusercontent.com/29528531/201659154-5e2d6d79-5c12-4ae6-bb2b-f326441ea00d.png)

- similar to dependabot, but better!
  - crazy amount of features and configuration options에 혼란스러울 사람들을 위한 help repo 운영: https://github.com/renovatebot/config-help

#### datasources, dependency ecosystems 비교
(https://blog.frankel.ch/renovate-alternative-dependabot/)
> The dependabot is **limited in the list of ecosystems it supports**
> Worse, Dependabot doesn’t accept contributions to add new ecosystems.

- [dependabot's supported repositories and ecosystems](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/about-dependabot-version-updates#supported-repositories-and-ecosystems)
  - bundler, cargo, composer, docker, Hex, elm-package, gitsubmodule, github-actions, go modules, gradle, maven, npm, NuGet, pip, pipenv, pip-compile, poetry, pub, Terraform, yarn
- [renovate's supported managers](https://docs.renovatebot.com/modules/manager/)
  - <img width="961" alt="image" src="https://user-images.githubusercontent.com/29528531/201522467-18ee8190-ead4-41fe-82ca-da9552697d44.png">
- [renovate's supported datasources](https://docs.renovatebot.com/modules/datasource/)
  - adoptium-java, artifactory, aws-machine-image, aws-rds, azure-pipelines-tasks, bitbucket-tags, cdnjs, clojure, conan, conda, cpan, crate, dart, docker, dotnet, flutter-version, galaxy, galaxy-collection, git-refs, git-tags, github-releases, github-tags, gitlab-packages, gitlab-releases, gitlab-tags, go, golang-version, gradle-version, helm, hermit, hex, jenkins-plugins, kubernetes-api, maven, node, npm, nuget, orb, packagist, pod, puppet-forge, pypi, repology, ruby-version, rubygems, sbt-package, sbt-plugin, terraform-module, terraform-provider.

### configurations 비교
예를 들면 이런 느낌..?    
<img width="677" alt="image" src="https://user-images.githubusercontent.com/29528531/201523111-6b7c6fc5-9df8-4b96-ae12-6191e1c2e82b.png">


### Especially Useful features of renovate:

- Supports more than 70 [languages and package managers](https://docs.renovatebot.com/modules/manager/#supported-managers), k8s 다루는 입장에서 supported managers에 `helm`, `argocd`, `kubernetes`!! 너무 감사..
- [Shared configurations (presets)](https://docs.renovatebot.com/key-concepts/presets/), 재사용 가능한 presets 
- Each rule can be customized either globally [or specified per package](https://docs.renovatebot.com/configuration-options/#packagerules)
- [there is a special regexManager](https://docs.renovatebot.com/configuration-options/#regexmanagers) that allows you to transform patterns into dependencies
- dependency dashboard로 현재 update가 필요한 dependencies, open된 PR들을 한 눈에 파악할 수 있다.    
    <img width="265" alt="image" src="https://user-images.githubusercontent.com/29528531/201658344-7f3c4bfd-9e40-48d3-b247-42dfe4d04f91.png">    
    <img width="414" alt="image" src="https://user-images.githubusercontent.com/29528531/201658405-b1c4a328-2525-4ce3-bbad-26997900b65c.png">


- renovate grouping
  - 예를 들어 k8s client-go api를 사용하는 go application의 의존성을 살펴보자.   
      <img width="311" alt="image" src="https://user-images.githubusercontent.com/29528531/201523337-b93a8b00-110b-4baf-bef2-bbe5566ba442.png">   

  - k8s version upgrade되면 저거 minor 버전 다 올라가는데ㅠ
  - dependabot을 쓰는 집에서는...   
      <img width="444" alt="image" src="https://user-images.githubusercontent.com/29528531/201523286-c1f79cdf-2f02-4875-b2c8-6f3d41706034.png">   

  - renovate 쓰는 집에서는...   
      <img width="444" alt="image" src="https://user-images.githubusercontent.com/29528531/201523601-7865a761-122c-448a-bbd0-10f7155f27ae.png">   





## Use Cases
### 1. 각각의 branch가 특정 cluster와 연관된 argoCD GitOps repository
<img width="1271" alt="image" src="https://user-images.githubusercontent.com/29528531/201656625-f681824a-d8ab-4d9e-b50b-0c4779aa681e.png">

- 각 branch가 특정 cluster의 argoCD manifests를 포함, GitOps로 설정대로 application을 배포(sync)하는 repository를 가정해보자,
- 모든 cluster에는 특정 application의 manifest file이 포함된다. (여기서는 mysql)
- 만약 mysql 에 version upgrade가 필요한 경우, 모든 branch의 manifest files를 **일일히** 변경해주어야 한다.
- 이런 application이 많으면? branch(cluster)가 많으면!? 정말 *chore*한 일이 아닐 수 없다

- repository에 아래와 같은 `renovate.json5`를 package에 추가하여 일괄 업데이트할 수 있다. 
```json
{
  "extends": [
    "config:base"
  ],
  "baseBranches": [
    "clusterA",
    "clusterB",
    "clusterC",
    "clusterD"
  ],
  "repositories": ["your/repository"],
  "dependencyDashboardTitle": "Dependency Dashboard 🤖",
  "suppressNotifications": ["prIgnoreNotification"],
  "rebaseWhen": "conflicted",
  "commitBodyTable": true,
  "argocd": {
    "fileMatch": [".+\\.ya?ml$"]
  }
}
```


### 2. e2e test 등의 이유로 test code 곳곳에 image version 정보를 포함한 경우
<img width="1251" alt="image" src="https://user-images.githubusercontent.com/29528531/201670959-442dcbd4-948f-4d78-8bc8-67317ce6e029.png">

- 위처럼 version 정보를 포함하는 변수 등이 레포지토리 여러 곳에 분포해있다면, 자칫 각각 다른 version의 package를 가리키기 쉽고,
특정 package를 upgrade 해야할 때 각각을 모두 찾아 업데이트해야하며 실수할 가능성이 있다.
- renovate regexManager를 사용하면 위와 같은 정형화되지 않은 dependency도 관리할 수 있다.
```json
{
  "regexManagers": [
    {
      "description": "Process variables dependencies",
      "fileMatch": [
        ".yaml$",
        ".yml$",
        "Makefile"
      ],
      "matchStrings": [
        ".*(=\\s*|:\\s*)('|\")?(?<currentValue>[^\\s'\"]+)('|\")?\\s#\\supdate: datasource=(?<datasource>.*?) depName=(?<depName>.*?)( extractVersion=(?<extractVersion>.+?))?( versioning=(?<versioning>.*?))?\\s"
      ],
      "extractVersionTemplate": "{{#if extractVersion}}{{{extractVersion}}}{{/if}}",
      "versioningTemplate": "{{#if versioning}}{{{versioning}}}{{else}}semver{{/if}}"
    },
    {
      "description": "Update _VERSION variables in shell scripts",
      "fileMatch": [
        ".sh$"
      ],
      "matchStrings": [
        ".*=('|\")?(\\${[^:-]+:-)?(?<currentValue>[^\\s'\"]+)}('|\")?\\s*#\\supdate: datasource=(?<datasource>.*?) depName=(?<depName>.*?)( extractVersion=(?<extractVersion>.+?))?( versioning=(?<versioning>.*?))?\\s"
      ],
      "extractVersionTemplate": "{{#if extractVersion}}{{{extractVersion}}}{{/if}}",
      "versioningTemplate": "{{#if versioning}}{{versioning}}{{else}}semver{{/if}}"
    },
    {
      "description": "Update Docker Image dependencies _test.go files",
      "fileMatch": [
        "_test.go$"
      ],
      "matchStrings": [
        ".*[iI]mage:\\s+('|\\\"|`)?(?<depName>reg\\.navercorp\\.com[^:]+):(?<currentValue>[^\\s'\\\"`]+)('|\\\"|`)?([,\\s]*(\\/\\/|#)\\supdate: versioning=(?<versioning>.*))?"
      ],
      "versioningTemplate": "{{#if versioning}}{{{versioning}}}{{else}}docker{{/if}}",
      "datasourceTemplate": "docker",
    }
  ]
}
```


- refs: https://docs.renovatebot.com/