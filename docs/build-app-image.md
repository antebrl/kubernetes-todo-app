# CI/CD Pipeline for Automatic Container Image Build Process

This document describes the automatic build process for container images using a CI/CD pipeline. The pipeline uses Kaniko to build Docker images and push them to a container registry.

## Overview

The key part of this process involves the `build_container_image` job, which uses Kaniko to build and push Docker images.

## Pipeline Structure

### Pipeline Stages

```yaml
stages:
  - commit
```

### Pipeline Variables
```yaml
variables:
  DEVELOPMENT_FRONTEND_CONTAINER_NAME: 'development-frontend-container'
  DEVELOPMENT_FRONTEND_CONTAINER_TAG: "${CI_COMMIT_BRANCH}_${CI_COMMIT_SHORT_SHA}"
  DEVELOPMENT_BACKEND_CONTAINER_NAME: 'development-backend-container'
  DEVELOPMENT_BACKEND_CONTAINER_TAG: "${CI_COMMIT_BRANCH}_${CI_COMMIT_SHORT_SHA}"
  RELEASE_CONTAINER_NAME: 'release-container'
  RELEASE_CONTAINER_TAG: "${CI_COMMIT_BRANCH}_${CI_COMMIT_SHORT_SHA}"
```

### Build Job

```yaml
.build_container_image:
  image:
    name: gcr.io/kaniko-project/executor:debug
    entrypoint: [ '' ]
  variables:
    DOCKERFILE_LOCATION: 'unset'
    CONTAINER_NAME: 'unset'
    TAG_NAME: 'unset'
  script:
    - mkdir -p /kaniko/.docker
    - echo "DOCKERFILE_LOCATION" $DOCKERFILE_LOCATION
    - echo "CONTAINER_NAME" $CONTAINER_NAME
    - echo "TAG_NAME" $TAG_NAME
    - echo "{\"auths\":{\"$CI_REGISTRY\":{\"username\":\"$CI_REGISTRY_USER\",\"password\":\"$CI_REGISTRY_PASSWORD\"}}}" > /kaniko/.docker/config.json
    - |
      if [[ "$CREATE_LATEST_TAG" == "true" ]];
      then
        /kaniko/executor --context $DOCKERFILE_DIRECTORY --cache=true --dockerfile $DOCKERFILE_LOCATION --destination $CI_REGISTRY_IMAGE/$CONTAINER_NAME:$TAG_NAME --destination $CI_REGISTRY_IMAGE/$CONTAINER_NAME:latest 
      else
        /kaniko/executor --context $DOCKERFILE_DIRECTORY --cache=true --dockerfile $DOCKERFILE_LOCATION --destination $CI_REGISTRY_IMAGE/$CONTAINER_NAME:$TAG_NAME;
      fi
```

## Build of Frontend container

```yaml
create_frontend_development_container_image:
  stage: commit
  extends:
    - .build_container_image
  variables:
    DOCKERFILE_DIRECTORY: $CI_PROJECT_DIR/frontend/
    DOCKERFILE_LOCATION: $CI_PROJECT_DIR/frontend/Dockerfile
    CONTAINER_NAME: $DEVELOPMENT_FRONTEND_CONTAINER_NAME
    TAG_NAME: $DEVELOPMENT_FRONTEND_CONTAINER_TAG
    CREATE_LATEST_TAG: 'true'
  only:
    - branches
    - merge_requests
    - main
    - master
  except:
    - schedules
```