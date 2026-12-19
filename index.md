# About Me

I'm a Member of Technical Staff at Microsoft AI, building and operating CPU
and GPU infrastructure for LLM training. I've standardized cluster deployments
across six Azure regions and neocloud providers, cutting deployment time from
days to hours, and built fleet telemetry that scales to petabytes per day.
I help teams use these clusters throughout the training lifecycle.

## Professional Information

* [Resume](resume.pdf)
* [LinkedIn](https://www.linkedin.com/in/tpdownes/)

## Former lives

At Google, I was an early engineer on the [Cluster Toolkit][tk], an open source
tool for provisioning HPC and AI/ML infrastructure on Google Cloud. I led
implementation and support for GPU workloads under Slurm and helped grow the
Toolkit into a fully supported Cloud product used by customers such as
[World Labs][wl].

- [YouTube Series](https://goo.gle/HPCToolkitPlaylist)
- [Toolkit on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit)

I joined Google in its Professional Services organization, focused on HPC
customers. Examples of my work include:

- a pipeline for a Life Sciences tech company that published golden data sets
  for use in batch and Kubernetes workloads
- a custom autoscaler for GKE that handled high rates of Spot preemption at the
  customer's extreme scale; a similar solution was later adopted by Google
  Kubernetes Engine

Before Google, I worked for [Univa] (acquired by Altair) where I led its
Professional Services team. We helped customers adopt [Navops Launch][launch]
to autoscale Univa Grid Engine clusters in the cloud with a focus on life
sciences.

At even higher [redshift], I managed a team of DevOps engineers at the [Center
for Gravitation, Cosmology, and Astrophysics](https://cgca.uwm.edu) supporting
the [LIGO experiment](https://www.ligo.org). LIGO observes black holes and
neutron stars through their impact on gravity rather than by light. We were
responsible for delivering computing services critical to the collaboration's
scientific objectives. Examples include:

* 6000 core computing cluster running [HTCondor][htcondor]
* [LIGO GitLab](https://git.ligo.org): managing our analysis libraries through
  proper continuous integration techniques. Over 1000 users migrated to this
  service, replacing a long list of duplicative (and older) services such as
  CVS, SVN, Jenkins.
* [GraceDB](https://gracedb.ligo.org). GraceDB is a web portal (on AWS) that
  coordinates near-real-time observations by partner observatories when the
  LIGO/Virgo network detects a gravitational wave event. In 2017, the LIGO/Virgo
  detection of a binary neutron star meger -- and follow-up by 50 observatories!
  -- was [Science Magazine's Breakthrough of the Year][sciencemag].

## Talks

* [Open Mic Night at Milwaukee Big Data Meetup](open-mic-night.pptx)
* [LIGO Containers in diverse computing environments](https://agenda.hep.wisc.edu/event/1201/session/13/contribution/34/material/slides/1.pdf)
* [Effective use of cgroups in HTCondor](https://research.cs.wisc.edu/htcondor/HTCondorWeek2017/presentations/WedDownes_cgroups.pdf)

[tk]: https://cloud.google.com/cluster-toolkit
[redshift]: https://en.wikipedia.org/wiki/Hubble%27s_law
[Univa]: https://www.univa.com/
[launch]: https://www.univa.com/products/navops.php
[htcondor]: https://research.cs.wisc.edu/htcondor/
[sciencemag]: https://vis.sciencemag.org/breakthrough2017/
[wl]: https://cloud.google.com/blog/topics/startups/startup-summit-new-ai-models-isv-springboard-go-to-market
