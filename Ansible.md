## What is Ansible?

Ansible is a radically simple IT orchestration engine that makes your applications and systems easier to deploy. Avoid writing scripts or custom code to deploy and update your applications — automate in a language that approaches plain English, using SSH, with no agents to install on remote systems. 

## Links
 * [GitHub](https://github.com/ansible/ansible) ([mine](https://github.com/jhermann/ansible))
 * [Documentation](http://docs.ansible.com/)
 * [Ansible Galaxy](https://galaxy.ansible.com/)

## Articles & Howtos

 * [Testing Ansible Roles with Travis CI on GitHub](https://servercheck.in/blog/testing-ansible-roles-travis-ci-github)

## Installing a pre-release version
This installs a tagged release candidate into its own virtualenv:

```sh
# Get shallow working copy (single branch in detached state)
tag="v1.9.0-0.2.rc2"
git clone "https://github.com/ansible/ansible.git" --branch "$tag" --single-branch "ansible-$tag"
cd "ansible-$tag"
git submodule update --init --recursive

# Create virtualenv
/usr/bin/virtualenv .venv/ansible
. .venv/ansible/bin/activate
pip install -r test-requirements.txt
##pip install nose mock passlib # tests
##sed -i~ -r -e "s~'ansible': 'lib/ansible'~'': 'lib'~" setup.py 
python setup.py develop -U

# Give it a spin
ansible --version
ansible localhost -m setup -a "filter=*distribution*"
make tests
```
