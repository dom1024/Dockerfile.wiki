
# 将3rd_src文件夹压缩成压缩包
<pre><code>
tar -zcvf 3rd_src.tar.gz 3rd_src
</code></pre>
# 根据版本号制作基础镜像
<pre><code>
docker build -f Dockerfile-cplus-dev -t wusong1024/xone-cplus-dev:v1.0.4 .
docker build -f Dockerfile-cplus-deploy -t wusong1024/xone-cplus-deploy:v1.0.4 .
</code></pre>
# 将最新的2个镜像打标签为lasest
<pre><code>
docker tag wusong1024/xone-cplus-dev:v1.0.4 wusong1024/xone-cplus-dev:latest
docker tag wusong1024/xone-cplus-deploy:v1.0.4 wusong1024/xone-cplus-deploy:latest
</code></pre>
# push制作完成的基础镜像到dockerhub
<pre><code>
docker push wusong1024/xone-cplus-dev:v1.0.4
docker push wusong1024/xone-cplus-deploy:v1.0.4
docker push wusong1024/xone-cplus-dev:latest
docker push wusong1024/xone-cplus-deploy:latest
</code></pre>
# 基于最新基础镜像编译最新XONE的代码和运行镜像
<pre><code>
docker build -f Dockerfile
</code></pre>
