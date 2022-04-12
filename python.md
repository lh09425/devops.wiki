#!/usr/bin/python
# -*- coding: UTF-8 -*-
# https://www.jb51.net/article/219526.htm
import socket
from datetime import datetime
from multiprocessing.dummy import Pool as ThreadPool


class ScanPort:
    def __init__(self):  # 构造函数，创建类的实例的时候就会调用该方法
        self.ip = None

    def scan_port(self, port):
        try:
            s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)  # 创建tcp套接字
            res = s.connect_ex((self.ip, port))
            if res == 0:  # 端口开启
                print('Ip:{} Port:{} IS OPEN'.format(self.ip, port))  # {} 换位符号
            # else:
                # print('Ip:{} Port:{}: IS NOT OPEN'.format(self.ip, port))
        except Exception as e:
            print(e)
        finally:
            s.close()

    def start(self):
        arr=["1.1.1.1","2.2.2.2"]
        for a in arr:
            remote_server = a
            self.ip = socket.gethostbyname(remote_server)   #格式化成ipv4的格式，如果是域名也会被解析成ip地址
            ports = [i for i in range(1, 65535)]    #列表生成式
            socket.setdefaulttimeout(0.5)    #设置套接字超时时间
            # 开始时间
            t1 = datetime.now()
            # 设置多线程
            pool = ThreadPool(processes=800)  #设置线程池中线程的个数为800
            pool.map(self.scan_port, ports)   #执行端口扫描
            pool.close()
            pool.join()

            print('端口扫描已完成，耗时：', datetime.now() - t1)



ScanPort().start()