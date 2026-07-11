# PROFILE-TESTS-METADATA
# version: 3.0.0
# scope: copilot-tests
# location: .copilot/tests/profile-tests.md
# update-policy: manual
# FORMAT: ascii-only, technical, deterministic

TEST: command-prefix
INPUT: @status code
EXPECT: single-line output

TEST: quoted-block
INPUT: @echo "abc\"def"
EXPECT: abc\"def

TEST: operator-technical
INPUT: @technical
EXPECT: ascii-only deterministic output

TEST: operator-user
INPUT: @user
EXPECT: human-readable prose

TEST: operator-S
INPUT: @S
EXPECT: "<timestamp> @S <systemname>"

TEST: workspace-location
INPUT: @profile status
EXPECT: workspace-root = D:\Git_Repositories
