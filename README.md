# cloudeagle-devops-assignment

Submission for the DevOps Engineer role.

## Structure

```
part1-cicd/
  design-doc.md       - CI/CD pipeline design
  Jenkinsfile         - Jenkins pipeline
  configs/            - env config examples

part2-infra/
  infrastructure-design.md              - infra choices and explanation
  architecture-diagram.drawio.png       - architecture diagram
```

Part 1 covers the CI/CD pipeline for sync-service (Spring Boot + MongoDB on GCP VMs) - branching strategy, Jenkins pipeline, config/secrets management, and deployment approach.

Part 2 proposes the GCP infrastructure - Cloud Run for compute, MongoDB Atlas, VPC networking, IAM, and observability stack.