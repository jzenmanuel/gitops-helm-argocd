# GitOps con Helm y Argo CD

Proyecto académico para demostrar un flujo GitOps utilizando:

- Kubernetes
- Minikube
- Helm
- GitHub
- Argo CD

El Helm Chart despliega una aplicación web basada en Nginx.

Argo CD monitorea el repositorio Git y sincroniza automáticamente
los cambios realizados en values.yaml con el clúster Kubernetes.
