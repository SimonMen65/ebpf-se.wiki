Usage of eBPF-SE

# 1. Pull Docker
```console
docker pull simonm65/se-in-docker:stable
```
```console
docker run -it simonm65/se-in-docker:stable
```
# 2. Run test
```console
su simon
cd ~/ebpf-se/examples
./auto-test.sh
```

If result is `All tasks completed successfully.`
That means all example programs successfully finished making.
