--- <br>
\- name: Check Disk Space Usage on partition '/' <br>
  hosts: ALL_group <br>
  gather_facts: no <br>
  vars: <br>
    partition: / <br>
    usage: 70 <br>
  tasks: <br>
    - name: "Check disk space on partition '/'" <br>
      shell: | <br>
        [[ `df -h {{ partition }} | tail -n 1 | awk '{print $5 }' | tr -d %` -gt  {{ usage }} ]]&& echo BAD || echo GOOD <br>
      register: 'result' <br>
    - name: "Check resualt on disk space on partition '/'" <br>
      assert: <br>
        that: <br>
          - "'GOOD' in result.stdout" <br>
        fail_msg: "***ERROR disk space on partion '/' is over the limit" <br>
        success_msg: "***OK disk space on partion '/' is under the limit" <br>