# Ansible-for-DevOps-Engineers

![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=for-the-badge&logo=ansible&logoColor=white)

![](Ansible.png)

## Navigation

- [Exercises](#exercises)
  - [Ansible - My First Task](#ansible---my-first-task) (Q1)
  - [Ansible - Update and upgrade APT packages task](#ansible---update-and-upgrade-apt-packages-task) (Q2)
  - [Ansible - My First Playbook](#ansible---my-first-playbook) (Q3)
- [Questions](#questions)
  - [Ansible Self Assessment](#ansible-self-assessment) (Q4-9)
  - [Ansible - Inventory](#ansible---inventory) (Q10-11)
  - [Ansible - Variables](#ansible---variables) (Q12-17)
  - [Ansible - Playbooks and Roles](#ansible---playbooks-and-roles) (Q18-23)
  - [Ansible - Error Handling](#ansible---error-handling) (Q24-26)
  - [Ansible - Playbooks and Variables](#ansible---playbooks-and-variables) (Q27-30)
  - [Ansible - True or False](#ansible---true-or-false) (Q31-38)
  - [Ansible - Forks, Serial and Throttle](#ansible---forks-serial-and-throttle) (Q39)
  - [Ansible - Pull and Vault](#ansible---pull-and-vault) (Q40-41)
  - [Ansible - Conditionals and Loops](#ansible---conditionals-and-loops) (Q42)
  - [Ansible - Filters](#ansible---filters) (Q43-44)
  - [Ansible - Conditionals](#ansible---conditionals) (Q45)
  - [Ansible - Plugins](#ansible---plugins) (Q46)
  - [Ansible - Include and Import](#ansible---include-and-import) (Q47)
  - [Ansible - Editing Files](#ansible---editing-files) (Q48)
  - [Ansible - Execution and Strategy](#ansible---execution-and-strategy) (Q49-52)
  - [Ansible - Testing](#ansible---testing) (Q53-55)
  - [Ansible - Debugging](#ansible---debugging) (Q56)
  - [Ansible - Collections](#ansible---collections) (Q57)

## Exercises

## Ansible - My First Task

<details>
<summary><b><i>1.Write a task to create the directory '/tmp/new_directory'</i></b></summary>

$\color{green}{\text{Answer}}$

```yaml
- name: Create a new directory
  file:
    path: "/tmp/new_directory"
    state: directory
```

</details>

## Ansible - Update and upgrade APT packages task

<details>
<summary><b><i>2.Write a task to update and upgrade apt packages</i></b></summary>

$\color{green}{\text{Answer}}$

```yaml
- name: "update and upgrade apt packages."
  become: yes
  apt:
    upgrade: yes
    update_cache: yes
```

</details>

## Ansible - My First Playbook

<details>
<summary><b><i>3.My first playbook

1. Write a playbook that will:
   - Install the package zlib
   - Create the file `/tmp/some_file`
2. Run the playbook on a remote host

</i></b></summary>

$\color{green}{\text{Answer}}$

1. `vi first_playbook.yml`

```yaml
- name: Install zlib and create a file
  hosts: some_remote_host
  tasks:
    - name: Install zlib
      package:
        name: zlib
        state: present
      become: yes
    - name: Create the file /tmp/some_file
      file:
        path: '/tmp/some_file'
        state: touch
```

2. First, edit the inventory file: `vi /etc/ansible/hosts`

```
[some_remote_host]
some.remoted.host.com
```

Run the playbook

```
ansible-playbook first_playbook.yml
```

</details>

## Questions

## Ansible Self Assessment

<details>
<summary><b><i>4.Describe each of the following components in Ansible, including the relationship between them:

- Task
- Inventory
- Module
- Play
- Playbook
- Role

</i></b></summary>

$\color{green}{\text{Answer}}$

- Task – a call to a specific Ansible module
- Module – the actual unit of code executed by Ansible on your own host or a remote host. Modules are indexed by category (database, file, network, …) and also referred to as task plugins.
- Inventory – An inventory file defines hosts and/or groups of hosts on which Ansible tasks executed upon. The inventory file can be in one of many formats, depending on the inventory plugins you have. The most common formats are INI and YAML.
- Play – One or more tasks executed on a given host(s)
- Playbook – One or more plays. Each play can be executed on the same or different hosts
- Role – Ansible roles allows you to group resources based on certain functionality/service such that they can be easily reused. In a role, you have directories for variables, defaults, files, templates, handlers, tasks, and metadata. You can then use the role by simply specifying it in your playbook.

</details>

<details>
<summary><b><i>5.How Ansible is different from other automation tools? (e.g. Chef, Puppet, etc.)</i></b></summary>

$\color{green}{\text{Answer}}$

Ansible is:

- Agentless
- Minimal run requirements (Python & SSH) and simple to use
- Default mode is "push" (it supports also pull)
- Focus on simpleness and ease-of-use

</details>

<details>
<summary><b><i>6.True or False? Ansible follows the mutable infrastructure paradigm</i></b></summary>

$\color{green}{\text{Answer}}$

True. In immutable infrastructure approach, you'll replace infrastructure instead of modifying it.
Ansible rather follows the mutable infrastructure paradigm where it allows you to change the configuration of different components, but this approach is not perfect and has its own disadvantages like "configuration drift" where different components may reach different state for different reasons.

</details>

<details>
<summary><b><i>7.True or False? Ansible uses declarative style to describe the expected end state</i></b></summary>

$\color{green}{\text{Answer}}$

False. It uses a procedural style.

</details>

<details>
<summary><b><i>8.What kind of automation you wouldn't do with Ansible and why?</i></b></summary>

$\color{green}{\text{Answer}}$

While it's possible to provision resources with Ansible, some prefer to use tools that follow immutable infrastructure paradigm. Ansible doesn't saves state by default. So a task that creates 5 instances for example, when executed again will create additional 5 instances (unless additional check is implemented or explicit names are provided) while other tools might check if 5 instances exist. If only 4 exist (by checking the state file for example), one additional instance will be created to reach the end goal of 5 instances.

</details>

<details>
<summary><b><i>9.How do you list all modules and how can you see details on a specific module?</i></b></summary>

$\color{green}{\text{Answer}}$

`ansible-doc -l` for list of modules and `ansible-doc [module_name]` for detailed information on a specific module

</details>

## Ansible - Inventory

<details>
<summary><b><i>10.What is an inventory file and how do you define one?</i></b></summary>

$\color{green}{\text{Answer}}$

An inventory file defines hosts and/or groups of hosts on which Ansible tasks executed upon.

An example of inventory file:

```
192.168.1.2
192.168.1.3
192.168.1.4

[web_servers]
190.40.2.20
190.40.2.21
190.40.2.22
```

</details>

<details>
<summary><b><i>11.What is a dynamic inventory file? When you would use one?</i></b></summary>

$\color{green}{\text{Answer}}$

A dynamic inventory file tracks hosts from one or more sources like cloud providers and CMDB systems.

You should use one when using external sources and especially when the hosts in your environment are being automatically spun up and shut down, without you tracking every change in these sources.

</details>

## Ansible - Variables

<details>
<summary><b><i>12.Modify the following task to use a variable instead of the value "zlib" and have "zlib" as the default in case the variable is not defined

```yaml
- name: Install a package
  package:
    name: "zlib"
    state: present
```

</i></b></summary>

$\color{green}{\text{Answer}}$

```yaml
- name: Install a package
  package:
    name: "{{ package_name|default('zlib') }}"
    state: present
```

</details>

<details>
<summary><b><i>13.How to make the variable "use_var" optional?

```yaml
- name: Install a package
  package:
    name: "zlib"
    state: present
    use: "{{ use_var }}"
```

</i></b></summary>

$\color{green}{\text{Answer}}$

With "default(omit)"

```yaml
- name: Install a package
  package:
    name: "zlib"
    state: present
    use: "{{ use_var|default(omit) }}"
```

</details>

<details>
<summary><b><i>14.What would be the result of the following play?

```yaml
---
- name: Print information about my host
  hosts: localhost
  gather_facts: 'no'
  tasks:
      - name: Print hostname
        debug:
            msg: "It's me, {{ ansible_hostname }}"
```

</i></b></summary>

$\color{green}{\text{Answer}}$

When given a written code, always inspect it thoroughly. If your answer is "this will fail" then you are right. We are using a fact (ansible_hostname), which is a gathered piece of information from the host we are running on. But in this case, we disabled facts gathering (gather_facts: no) so the variable would be undefined which will result in failure.

</details>

<details>
<summary><b><i>15.When the value '2017' will be used in this case: `{{ lookup('env', 'BEST_YEAR') | default('2017', true) }}`?</i></b></summary>

$\color{green}{\text{Answer}}$

when the environment variable 'BEST_YEAR' is empty or false.

</details>

<details>
<summary><b><i>16.If the value of certain variable is 1, you would like to use the value "one", otherwise, use "two". How would you do it?</i></b></summary>

$\color{green}{\text{Answer}}$

`{{ (certain_variable == 1) | ternary("one", "two") }}`

</details>

<details>
<summary><b><i>17.The value of a certain variable you use is the string "True". You would like the value to be a boolean. How would you cast it?</i></b></summary>

$\color{green}{\text{Answer}}$

`{{ some_string_var | bool }}`

</details>

## Ansible - Playbooks and Roles

<details>
<summary><b><i>18.You want to run Ansible playbook only on specific minor version of your OS, how would you achieve that?</i></b></summary>

$\color{green}{\text{Answer}}$

By using the `when` condition with the facts Ansible gathers about the host. The OS version is stored in `ansible_facts['distribution_version']`, so I can check it there.

```yaml
- hosts: all
  tasks:
    - name: Run only on version 8.6
      debug:
        msg: "This host is on 8.6"
      when: ansible_facts['distribution_version'] == "8.6"
```

Facts gathering must be on (it is by default), otherwise the variable is not defined.

</details>

<details>
<summary><b><i>19.What the "become" directive used for in Ansible?</i></b></summary>

$\color{green}{\text{Answer}}$

It is used to run a task or a play with a different user, usually with higher privileges. By default it uses sudo and becomes root. If I want another user I can set `become_user`.

```yaml
- name: Install nginx
  package:
    name: nginx
    state: present
  become: yes
```

</details>

<details>
<summary><b><i>20.What are facts? How to see all the facts of a certain host?</i></b></summary>

$\color{green}{\text{Answer}}$

Facts are information about the managed host that Ansible collects at the start of a play, like the OS, IP address, hostname, memory, CPU and so on. They are collected by the `setup` module when `gather_facts` is enabled.

To see all the facts of a host:

```
ansible <hostname> -m setup
```

Or inside a playbook:

```yaml
- name: Show all facts
  debug:
    var: ansible_facts
```

</details>

<details>
<summary><b><i>21.What would be the result of running the following task? How to fix it?

```yaml
- hosts: localhost
  tasks:
      - name: Install zlib
        package:
          name: zlib
          state: present
```

</i></b></summary>

$\color{green}{\text{Answer}}$

It will fail if the user running the playbook is not root, because installing a package needs root privileges.

To fix it, add `become: yes` to the task:

```yaml
- hosts: localhost
  tasks:
      - name: Install zlib
        package:
          name: zlib
          state: present
        become: yes
```

Also, the package name can be different between distros (for example `zlib1g` on Debian/Ubuntu), so check that too if it still fails.

</details>

<details>
<summary><b><i>22.Which Ansible best practices are you familiar with?. Name at least three</i></b></summary>

$\color{green}{\text{Answer}}$

- Use roles to group things by service or function, so they can be reused
- Give every task a clear `name`, so the output is easy to read
- Use variables instead of hardcoding values
- Keep secrets in Ansible Vault, not in plain text
- Prefer modules over `shell` or `command`, because modules are idempotent
- Keep playbooks and inventory in version control (Git)
- Use `ansible-lint` to check the playbooks

</details>

<details>
<summary><b><i>23.Explain the directory layout of an Ansible role</i></b></summary>

$\color{green}{\text{Answer}}$

```
my_role/
  tasks/
  handlers/
  defaults/
  vars/
  files/
  templates/
  meta/
```

- `tasks`: the main list of tasks the role runs (starts from `main.yml`)
- `handlers`: handlers, for example restart a service when something changes
- `defaults`: default values for the role variables, lowest priority so they are easy to override
- `vars`: variables of the role, higher priority than defaults
- `files`: static files that get copied to the host
- `templates`: Jinja2 templates (`.j2`) that get rendered and copied
- `meta`: info about the role, like dependencies on other roles

You can create this layout with `ansible-galaxy init my_role`.

</details>

## Ansible - Error Handling

<details>
<summary><b><i>24.What 'blocks' are used for in Ansible?</i></b></summary>

$\color{green}{\text{Answer}}$

A block groups a few tasks together. It is useful for two things:

- Apply something once to all the tasks inside, like `when`, `become` or `tags`, instead of repeating it on every task
- Handle errors, using `rescue` and `always` together with the block

```yaml
- block:
    - name: Install nginx
      package:
        name: nginx
        state: present
    - name: Start nginx
      service:
        name: nginx
        state: started
  when: ansible_facts['os_family'] == "RedHat"
  become: yes
```

</details>

<details>
<summary><b><i>25.How do you handle errors in Ansible?</i></b></summary>

$\color{green}{\text{Answer}}$

There are a few ways:

- `ignore_errors: yes` keeps the playbook going even if the task fails
- `failed_when` lets me decide myself when a task counts as failed
- `block`, `rescue` and `always` work like try, catch and finally
- `register` saves the result of a task, so I can check it in the next tasks
- `any_errors_fatal` stops the whole play on all hosts if one host fails

```yaml
- name: Check the app
  command: /opt/app/check.sh
  register: result
  failed_when: "'ERROR' in result.stdout"
```

</details>

<details>
<summary><b><i>26.You would like to run a certain command if a task fails. How would you achieve that?</i></b></summary>

$\color{green}{\text{Answer}}$

The best way is `block` and `rescue`. The tasks in `rescue` run only when something in the block fails.

```yaml
- block:
    - name: Run the main task
      command: /opt/app/deploy.sh
  rescue:
    - name: Run this if it failed
      command: /opt/app/rollback.sh
```

Another way is to use `ignore_errors` with `register`, and then run the command with a `when` on the result:

```yaml
- name: Run the main task
  command: /opt/app/deploy.sh
  register: deploy_result
  ignore_errors: yes

- name: Run this if it failed
  command: /opt/app/rollback.sh
  when: deploy_result is failed
```

</details>

## Ansible - Playbooks and Variables

<details>
<summary><b><i>27.Write a playbook to install 'zlib' and 'vim' on all hosts if the file '/tmp/mario' exists on the system.</i></b></summary>

$\color{green}{\text{Answer}}$

```yaml
---
- hosts: all
  vars:
      mario_file: /tmp/mario
      package_list:
          - 'zlib'
          - 'vim'
  tasks:
      - name: Check for mario file
        stat:
            path: "{{ mario_file }}"
        register: mario_f

      - name: Install zlib and vim if mario file exists
        become: "yes"
        package:
            name: "{{ item }}"
            state: present
        with_items: "{{ package_list }}"
        when: mario_f.stat.exists
```

</details>

<details>
<summary><b><i>28.Write a single task that verifies all the files in files_list variable exist on the host</i></b></summary>

$\color{green}{\text{Answer}}$

```yaml
- name: Ensure all files exist
  assert:
    that:
      - item.stat.exists
  loop: "{{ files_list }}"
```

</details>

<details>
<summary><b><i>29.Write a playbook to deploy the file '/tmp/system_info' on all hosts except for controllers group, with the following content

```
I'm <HOSTNAME> and my operating system is <OS>
```

Replace `<HOSTNAME>` and `<OS>` with the actual data for the specific host you are running on

</i></b></summary>

$\color{green}{\text{Answer}}$

The playbook to deploy the system_info file

```yaml
---
- name: Deploy /tmp/system_info file
  hosts: all:!controllers
  tasks:
      - name: Deploy /tmp/system_info
        template:
            src: system_info.j2
            dest: /tmp/system_info
```

The content of the system_info.j2 template

```
# {{ ansible_managed }}
I'm {{ ansible_hostname }} and my operating system is {{ ansible_distribution }
```

</details>

<details>
<summary><b><i>30.The variable 'whoami' defined in the following places:

- role defaults -> whoami: mario
- extra vars (variables you pass to Ansible CLI with -e) -> whoami: toad
- host facts -> whoami: luigi
- inventory variables (doesn't matter which type) -> whoami: browser

According to variable precedence, which one will be used?

</i></b></summary>

$\color{green}{\text{Answer}}$

The right answer is 'toad'.

Variable precedence is about how variables override each other when they set in different locations. If you didn't experience it so far I'm sure at some point you will, which makes it a useful topic to be aware of.

In the context of our question, the order will be extra vars (always override any other variable) -> host facts -> inventory variables -> role defaults (the weakest).

Here is the order of precedence from least to greatest (the last listed variables winning prioritization):

1. command line values (eg "-u user")
2. role defaults [[1]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id15)
3. inventory file or script group vars [[2]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id16)
4. inventory group_vars/all [[3]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id17)
5. playbook group_vars/all [[3]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id17)
6. inventory group_vars/* [[3]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id17)
7. playbook group_vars/* [[3]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id17)
8. inventory file or script host vars [[2]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id16)
9. inventory host_vars/* [[3]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id17)
10. playbook host_vars/* [[3]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id17)
11. host facts / cached set_facts [[4]](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#id18)
12. play vars
13. play vars_prompt
14. play vars_files
15. role vars (defined in role/vars/main.yml)
16. block vars (only for tasks in block)
17. task vars (only for the task)
18. include_vars
19. set_facts / registered vars
20. role (and include_role) params
21. include params
22. extra vars (always win precedence)

A full list can be found at [PlayBook Variables](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#ansible-variable-precedence). Also, note there is a significant difference between Ansible 1.x and 2.x.

</details>

## Ansible - True or False

<details>
<summary><b><i>31.True or False? A module is a collection of tasks</i></b></summary>

$\color{green}{\text{Answer}}$

False. A module is the unit of code that a task calls. A play, a playbook or a role is what holds a collection of tasks.

</details>

<details>
<summary><b><i>32.True or False? It's better to use shell or command instead of a specific module</i></b></summary>

$\color{green}{\text{Answer}}$

False. A specific module is better because it is idempotent and knows the state it should reach. `shell` and `command` just run whatever you give them every time, so use them only when there is no module for the job.

</details>

<details>
<summary><b><i>33.True or False? Host facts override play variables</i></b></summary>

$\color{green}{\text{Answer}}$

False. In the variable precedence list, host facts come before play vars, so play vars win.

</details>

<details>
<summary><b><i>34.True or False? A role might include the following: vars, meta, and handlers</i></b></summary>

$\color{green}{\text{Answer}}$

True. A role can have the `vars`, `meta` and `handlers` directories, together with `tasks`, `defaults`, `files` and `templates`.

</details>

<details>
<summary><b><i>35.True or False? Dynamic inventory is generated by extracting information from external sources</i></b></summary>

$\color{green}{\text{Answer}}$

True. It pulls the hosts from sources like cloud providers or a CMDB, so the list stays updated when hosts are created or removed.

</details>

<details>
<summary><b><i>36.True or False? It's a best practice to use indentation of 2 spaces instead of 4</i></b></summary>

$\color{green}{\text{Answer}}$

True. 2 spaces is the common convention for YAML in Ansible, and the Ansible docs use it too. It is a style choice more than a rule, so the main thing is to stay consistent.

</details>

<details>
<summary><b><i>37.True or False? 'notify' used to trigger handlers</i></b></summary>

$\color{green}{\text{Answer}}$

True. A task uses `notify` to call a handler, and the handler runs at the end of the play, only if the task changed something.

</details>

<details>
<summary><b><i>38.True or False? This "hosts: all:!controllers" means 'run only on controllers group hosts'</i></b></summary>

$\color{green}{\text{Answer}}$

False. It means run on all hosts except the ones in the controllers group. The `!` is the exclude.

</details>

## Ansible - Forks, Serial and Throttle

<details>
<summary><b><i>39.Explain the Difference between Forks and Serial & Throttle.</i></b></summary>

$\color{green}{\text{Answer}}$

`serial` is like running the playbook for each host in turn, waiting for completion of the complete playbook before moving on to the next host.

`forks`=1 means run the first task in a play on one host before running the same task on the next host, so the first task will be run for each host before the next task is touched. Default fork is 5 in ansible.

```ini
[defaults]
forks = 30
```

```yaml
- hosts: webservers
  serial: 1
  tasks:
    - name: ...
```

Ansible also supports `throttle`. This keyword limits the number of workers up to the maximum set via the forks setting or serial. This can be useful in restricting tasks that may be CPU-intensive or interact with a rate-limiting API

```yaml
tasks:
- command: /path/to/cpu_intensive_command
  throttle: 1
```

</details>

## Ansible - Pull and Vault

<details>
<summary><b><i>40.What is ansible-pull? How is it different from how ansible-playbook works?</i></b></summary>

$\color{green}{\text{Answer}}$

`ansible-pull` pulls a playbook from a version control repo (like Git) and runs it on the host it is running on. It works in "pull" mode, so every managed host takes care of itself, usually with a cron job that runs it every few minutes.

`ansible-playbook` works in "push" mode. You run it from the control node and it connects to the hosts (over SSH) and runs the tasks there.

```
ansible-pull -U https://github.com/some-user/some-repo.git playbook.yml
```

Main differences:

- With `ansible-pull` Ansible and Git must be installed on each host, with `ansible-playbook` only on the control node
- `ansible-pull` is useful when you have a lot of hosts or hosts that are created automatically (like in autoscaling), because they configure themselves when they start
- With `ansible-pull` the playbook usually targets `localhost`, with `ansible-playbook` it targets the hosts from the inventory

</details>

<details>
<summary><b><i>41.What is Ansible Vault?</i></b></summary>

$\color{green}{\text{Answer}}$

Ansible Vault is used to encrypt sensitive data like passwords and keys, so they can be kept in files (and in Git) without showing them in plain text. It can encrypt a full file or only a single variable.

Common commands:

```
ansible-vault create secrets.yml
ansible-vault encrypt secrets.yml
ansible-vault view secrets.yml
ansible-vault edit secrets.yml
ansible-vault decrypt secrets.yml
ansible-vault encrypt_string 'my_password' --name 'db_password'
```

To run a playbook that uses vault files, Ansible needs the vault password:

```
ansible-playbook playbook.yml --ask-vault-pass
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass
```

</details>

## Ansible - Conditionals and Loops

<details>
<summary><b><i>42.Demonstrate each of the following with Ansible:

- Conditionals
- Loops

</i></b></summary>

$\color{green}{\text{Answer}}$

Conditionals, using `when`:

```yaml
- name: Install nginx only on Debian based systems
  apt:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == "Debian"
```

Loops, using `loop`:

```yaml
- name: Create users
  user:
    name: "{{ item }}"
    state: present
  loop:
    - mario
    - luigi
    - peach
```

Both together, create the users only if the host is Debian based:

```yaml
- name: Create users on Debian based systems
  user:
    name: "{{ item }}"
    state: present
  loop:
    - mario
    - luigi
    - peach
  when: ansible_facts['os_family'] == "Debian"
```

</details>

## Ansible - Filters

<details>
<summary><b><i>43.What are filters? Do you have experience with writing filters?</i></b></summary>

$\color{green}{\text{Answer}}$

Filters are functions (they come from Jinja2) that change or format the value of a variable. You use them with the `|` sign inside `{{ }}`.

```yaml
- debug:
    msg: "{{ name | upper }}"                  # MARIO
- debug:
    msg: "{{ my_list | join(', ') }}"          # mario, luigi, peach
- debug:
    msg: "{{ my_var | default('none') }}"      # 'none' if my_var is not defined
- debug:
    msg: "{{ some_string_var | bool }}"        # string "True" to boolean
```

Writing your own filter is done with a Python file in a `filter_plugins` directory, next to the playbook (or inside a role):

```python
# filter_plugins/my_filters.py
class FilterModule(object):
    def filters(self):
        return {'reverse_string': self.reverse_string}

    def reverse_string(self, value):
        return value[::-1]
```

Then it is used like any other filter:

```yaml
- debug:
    msg: "{{ 'mario' | reverse_string }}"      # oiram
```

</details>

<details>
<summary><b><i>44.Write a filter to capitalize a string</i></b></summary>

$\color{green}{\text{Answer}}$

For Ansible to find it, the function goes inside a `FilterModule` class in a file under the `filter_plugins` directory (for example `filter_plugins/my_filters.py`):

```python
class FilterModule(object):
    def filters(self):
        return {'cap': self.cap}

    def cap(self, string):
        return string.capitalize()
```

Then use it in a playbook like any other filter:

```yaml
- debug:
    msg: "{{ 'mario' | cap }}"      # Mario
```

</details>

## Ansible - Conditionals

<details>
<summary><b><i>45.You would like to run a task only if previous task changed anything. How would you achieve that?</i></b></summary>

$\color{green}{\text{Answer}}$

Save the result of the first task with `register`, then use `when` on the second task to check if it changed something.

```yaml
- name: Copy the config file
  copy:
    src: app.conf
    dest: /etc/app/app.conf
  register: copy_result

- name: Restart the app
  service:
    name: app
    state: restarted
  when: copy_result is changed
```

Another way is to use a handler. The first task calls it with `notify`, and the handler runs only if that task changed something:

```yaml
tasks:
  - name: Copy the config file
    copy:
      src: app.conf
      dest: /etc/app/app.conf
    notify: Restart the app

handlers:
  - name: Restart the app
    service:
      name: app
      state: restarted
```

</details>

## Ansible - Plugins

<details>
<summary><b><i>46.What are callback plugins? What can you achieve by using callback plugins?</i></b></summary>

$\color{green}{\text{Answer}}$

Callback plugins react to events while a playbook is running, like when a play starts, a task succeeds or fails, or the run ends. They control what you see on the screen and they can also trigger an action when an event happens.

Some things you can do with them:

- Change the output format (for example `yaml`, `json` or `minimal`)
- Show how long each task took (`profile_tasks`, `timer`)
- Send a notification to Slack or email when a playbook fails or finishes
- Save the results to a log file or to another system

To enable them, edit `ansible.cfg`:

```ini
[defaults]
stdout_callback = yaml
callbacks_enabled = timer, profile_tasks
```

`stdout_callback` sets the main output, and `callbacks_enabled` turns on extra callbacks.

</details>

## Ansible - Include and Import

<details>
<summary><b><i>47.What is the difference between `include_task` and `import_task`?</i></b></summary>

$\color{green}{\text{Answer}}$

The real names are `include_tasks` and `import_tasks`. Both bring tasks from another file into a playbook, but they work in a different way:

- `import_tasks` is static. Ansible reads the file when it parses the playbook, before running anything.
- `include_tasks` is dynamic. Ansible reads the file only when it reaches that task during the run.

What that means in practice:

- With `import_tasks` the tasks are visible in `--list-tasks`, with `include_tasks` they are not
- `when` and `tags` on an import are applied to every task inside the file. On an include they apply only to the include itself
- `include_tasks` can be used with a loop and the file name can use variables that are only known at runtime. `import_tasks` can't do that

```yaml
- name: Always use these tasks
  import_tasks: common.yml

- name: Use a file depending on the OS
  include_tasks: "{{ ansible_facts['os_family'] }}.yml"
```

</details>

## Ansible - Editing Files

<details>
<summary><b><i>48.File '/tmp/exercise' includes the following content

```
Goku = 9001
Vegeta = 5200
Trunks = 6000
Gotenks = 32
```

With one task, switch the content to:

```
Goku = 9001
Vegeta = 250
Trunks = 40
Gotenks = 32
```

</i></b></summary>

$\color{green}{\text{Answer}}$

```yaml
- name: Change saiyans levels
  lineinfile:
    dest: /tmp/exercise
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
  with_items:
    - { regexp: '^Vegeta', line: 'Vegeta = 250' }
    - { regexp: '^Trunks', line: 'Trunks = 40' }
    ...
```

</details>

## Ansible - Execution and Strategy

<details>
<summary><b><i>49.True or False? By default, Ansible will execute all the tasks in play on a single host before proceeding to the next host</i></b></summary>

$\color{green}{\text{Answer}}$

False. Ansible will execute a single task on all hosts before moving to the next task in a play. As for today, it uses 5 forks by default.
This behavior is described as "strategy" in Ansible and it's configurable.

</details>

<details>
<summary><b><i>50.What is a "strategy" in Ansible? What is the default strategy?</i></b></summary>

$\color{green}{\text{Answer}}$

A strategy in Ansible describes how Ansible will execute the different tasks on the hosts. By default Ansible is using the "Linear strategy" which defines that each task will run on all hosts before proceeding to the next task.

</details>

<details>
<summary><b><i>51.What strategies are you familiar with in Ansible?</i></b></summary>

$\color{green}{\text{Answer}}$

- Linear: the default strategy in Ansible. Run each task on all hosts before proceeding.
- Free: For each host, run all the tasks until the end of the play as soon as possible
- Debug: Run tasks in an interactive way

</details>

<details>
<summary><b><i>52.What the `serial` keyword is used for?</i></b></summary>

$\color{green}{\text{Answer}}$

It's used to specify the number (or percentage) of hosts to run the full play on, before moving to next number of hosts in the group.
For example:

```yaml
- name: Some play
  hosts: databases
  serial: 4
```

If your group has 8 hosts. It will run the whole play on 4 hosts and then the same play on another 4 hosts.

</details>

## Ansible - Testing

<details>
<summary><b><i>53.How do you test your Ansible based projects?</i></b></summary>

$\color{green}{\text{Answer}}$

There are a few levels of testing:

- Check the syntax and style: `ansible-playbook --syntax-check`, `yamllint` and `ansible-lint`
- Do a dry run with `ansible-playbook --check --diff`, which shows what would change without changing anything
- Run the playbook or role on a test environment (a VM or a container), before running it on real hosts
- Use Molecule to test roles automatically, including the idempotence check
- Run all of these in a CI pipeline so every change gets tested

</details>

<details>
<summary><b><i>54.What is Molecule? How does it works?</i></b></summary>

$\color{green}{\text{Answer}}$

It's used to rapidly develop and test Ansible roles. Molecule can be used to test Ansible roles against a variety of Linux Distros at the same time. This testing ability helps instill confidence of the automation today and as time go on while a role is maintained.

The basic flow of `molecule test` is:

1. Create the test instances (for example Docker containers)
2. Run the role on them (converge)
3. Run the role a second time to check idempotence
4. Run the verify step to check the result is what we expect
5. Destroy the instances

</details>

<details>
<summary><b><i>55.You run Ansible tests and you get "idempotence test failed". What does it mean? Why idempotence is important?</i></b></summary>

$\color{green}{\text{Answer}}$

It means that when the playbook or role was run a second time, some tasks still reported "changed". In an idempotent run, the second run should change nothing (`changed=0`).

Idempotence is important because:

- You can run the same playbook many times and always get the same result
- It is safe to re-run it, for example to fix a host that drifted from the wanted state
- The output shows only real changes, so it is easy to see when something unexpected happened

A common reason for this failure is using `command` or `shell` tasks, which run every time. They can be fixed with `creates`, `removes` or `changed_when`, or by using a proper module.

</details>

## Ansible - Debugging

<details>
<summary><b><i>56.How to find out the data type of a certain variable in one of the playbooks?</i></b></summary>

$\color{green}{\text{Answer}}$

```
"{{ some_var | type_debug }}"
```

For example, to print it in a task:

```yaml
- name: Show the type of some_var
  debug:
    msg: "{{ some_var | type_debug }}"
```

</details>

## Ansible - Collections

<details>
<summary><b><i>57.What are collections in Ansible?</i></b></summary>

$\color{green}{\text{Answer}}$

Ansible Collections are a way to package and distribute modules, roles, plugins, and documentation in a structured format. They help organize and distribute automation code efficiently, especially for complex environments.

Why Use Ansible Collections?

- Modular and reusable components
- Simplifies management of custom and third-party modules
- Provides a standardized way to distribute automation content
- Helps in version control and dependency management

</details>
