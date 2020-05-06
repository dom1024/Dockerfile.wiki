Welcome to the Dockerfile wiki!
1.将3rd_src文件夹压缩成压缩包
# tar -zcvf 3rd_src.tar.gz 3rd_src
2.根据版本号制作基础镜像
# docker build -f Dockerfile-cplus-dev -t wusong1024/xone-cplus-dev:v1.0.4 .
# docker build -f Dockerfile-cplus-deploy -t wusong1024/xone-cplus-deploy:v1.0.4 .
3.将最新的2个镜像打标签为lasest
# docker tag wusong1024/xone-cplus-dev:v1.0.4 wusong1024/xone-cplus-dev:latest
# docker tag wusong1024/xone-cplus-deploy:v1.0.4 wusong1024/xone-cplus-deploy:latest
4.push制作完成的基础镜像到dockerhub
# docker push wusong1024/xone-cplus-dev:v1.0.4
# docker push wusong1024/xone-cplus-deploy:v1.0.4
# docker push wusong1024/xone-cplus-dev:latest
# docker push wusong1024/xone-cplus-deploy:latest
5.基于最新基础镜像编译最新XONE的代码和运行镜像
# docker build -f Dockerfile 
