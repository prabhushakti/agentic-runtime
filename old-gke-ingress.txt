# TOP DOWN
                   USER / BROWSER
                         |
                         |
              Types https://argo.dev.gcp.com 
                         |
                         v
               +--------------------+
               |        DNS         |
               |                    |
               | argo.dev.gcp.com   |
               | gitea.dev.gcp.com  |
               | bstage.dev.gcp.com |
               |                    |
               | All resolve to     |
               | SAME PUBLIC IP     |
               +--------------------+
                         |
                         |
                         v
              PUBLIC IP: 34.xx.xx.xx 
                    PORT: 443
                         |
                         |
          =================================
                 GOOGLE CLOUD SIDE
          =================================
                         |
                         v
              +----------------------+
              | 1. FORWARDING RULE   |
              |                      |
              | Listens on:          |
              | Public IP            |
              | Port 443             |
              | Protocol TCP         |
              |                      |
              | Sends connection to  |
              | HTTPS Target Proxy   |
              +----------------------+
                         |
                         v
              +----------------------+
              | 2. TARGET HTTPS      |
              |       PROXY          |
              |                      |
              | Holds SSL certificate|
              |                      |
              | Terminates HTTPS     |
              |                      |
              | Decrypts request     |
              |                      |
              | Can now inspect:     |
              | Host: argo.dev.gcp.com
              +----------------------+
                         |
                         v
              +----------------------+
              | 3. URL MAP           |
              |                      |
              | Reads HTTP Host      |
              | header and matches    |
              | hostname             |
              |                      |
              | argo.dev.gcp.com     |
              |       |              |
              |       v              |
              | Argo Backend         |
              |                      |
              | gitea.dev.gcp.com    |
              |       |              |
              |       v              |
              | Gitea Backend        |
              |                      |
              | bstage.dev.gcp.com   |
              |       |              |
              |       v              |
              | Backstage Backend    |
              +----------------------+
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
   +--------------+ +--------------+ +--------------+
   | 4. BACKEND   | | 4. BACKEND   | | 4. BACKEND   |
   |    SERVICE   | |    SERVICE   | |    SERVICE   |
   |              | |              | |              |
   | Argo Backend | | Gitea Backend| | Backstage    |
   |              | |              | | Backend      |
   | Has Argo NEG | | Has Gitea NEG| | Has Bstage   |
   | as backend   | | as backend   | | NEG backend  |
   +--------------+ +--------------+ +--------------+
          |              |              |
          v              v              v
   +--------------+ +--------------+ +--------------+
   | 5. ARGO NEG  | | 5. GITEA NEG | | 5. BSTAGE NEG|
   |              | |              | |              |
   | Pod IP:Port  | | Pod IP:Port  | | Pod IP:Port  |
   |              | |              | |              |
   | 10.20.1.5    | | 10.20.1.8    | | 10.20.2.5    |
   | 10.20.1.6    | | 10.20.1.9    | | 10.20.2.6    |
   | 10.20.2.3    | |              | |              |
   +--------------+ +--------------+ +--------------+
          |              |              |
          v              v              v
   +--------------+ +--------------+ +--------------+
   | ARGO PODS    | | GITEA PODS   | | BACKSTAGE    |
   |              | |              | | PODS         |
   | Argo CD app  | | Gitea app    | | Backstage app|
   +--------------+ +--------------+ +--------------+

          =================================
                   GKE CLUSTER
          =================================

# Bottom Up
              YOU CREATE THESE
              (KUBERNETES SIDE)
                       |
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Deployment    Service       Ingress
          |            |            |
          |            |            |   kind: service
          v            v            |    annotations:
        Pods      NEG Annotation    |       cloud.google.com/neg: '{"ingress": true}'
                       |            |   type: clusteriP
                       v            |
                  GKE NEG           |
                       |            |
                       |            |
          +------------+------------+
                       |
                       v
          +--------------------------+  
          | GKE INGRESS CONTROLLER   |  This is the bridge between gke config and and gcp lb
          |                          |
          | Watches Kubernetes       |
          | Ingress and Services     |
          |                          |
          | Reconciles configuration |
          | with Google Cloud        |
          +--------------------------+
                       |
                       |
                       v
              GOOGLE CLOUD SIDE
                       |
                       v
          +--------------------------+
          | Creates/configures:      |
          |                          |
          | 1. Forwarding Rule       |
          | 2. Target HTTPS Proxy    |
          | 3. SSL Certificate       |
          | 4. URL Map               |
          | 5. Backend Services      |
          | 6. NEG attachments       |
          | 7. Health Checks         |
          +--------------------------+

REQUEST 1:
https://argo.dev.gcp.com
             |
             v
         DNS resolves
             |
             v
         SAME PUBLIC IP
             |
             v
       Forwarding Rule
             |
             v
       HTTPS Proxy
             |
             v
          URL MAP
             |
      Host = argo.dev.gcp.com
             |
             v
      Argo Backend Service
             |
             v
          Argo NEG
             |
             v
          Argo Pod

REQUEST 3:
https://bstage.dev.gcp.com
             |
             v
         DNS resolves
             |
             v
         SAME PUBLIC IP
             |
             v
       Forwarding Rule
             |
             v
       HTTPS Proxy
             |
             v
          URL MAP
             |
      Host = bstage.dev.gcp.com
             |
             v
     Backstage Backend Service
             |
             v
        Backstage NEG
             |
             v
        Backstage Pod

# important poins 
- DNS doesn't know anything about Kubernetes services or pods. It only resolves hostnames to an IP address. But The URL map is what differentiates the applications sharing that IP.
